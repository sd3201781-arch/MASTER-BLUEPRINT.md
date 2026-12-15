# MASTER-BLUEPRINT.md
MASTER-BLUEPRINT.md
Explanation of 001_minib_credits_and_reservations.sql

This is the credit-integrity layer of MINI.B. Everything else in the app (UI, provider calls, library, PWA) is replaceable; this file is the part that guarantees the spec's rules — "30 starter credits once, 5 per successful track, 0 per failure, never negative, never double-charged, never overspent under concurrency." I'll go section by section.

---

1. Tables — what each one stores

profiles — one row per user (user_id is the PK and FK to auth.users, cascade-deletes with the account). Stores display_name and timestamps. This is the user-facing metadata table; it has no credit meaning.

credit_accounts — one row per user. Holds the current balance and a starter_granted flag.

· balance integer not null default 0 check (balance >= 0) — the CHECK is the hard floor. Even if application code has a bug and tries balance = balance - 5 when balance is 3, Postgres refuses the update and raises. This is the last line of defence for "balances never go negative."
· starter_granted — a per-account flag recording that the one-time 30-credit grant has been issued.

music_generation_jobs — one row per generation attempt.

· user_id — owner.
· provider_prediction_id text unique — the ID returned by Replicate (or any future provider). The unique constraint makes it impossible for two jobs to point at the same provider prediction, which is one of the ways double-settlement can be blocked.
· prompt text not null check (char_length(prompt) between 8 and 500) — the spec's validation rule enforced at the DB, not just the UI. Even a buggy server cannot insert a 3-character prompt.
· duration_seconds ... check (duration_seconds in (8, 15, 30)) — only the three provider-supported durations can exist. No 4-minute rows can be inserted by mistake.
· status check (status in ('pending','processing','succeeded','failed')) — a small state machine. pending = reserved but provider not yet confirmed. processing = provider accepted, prediction running. succeeded / failed = terminal.
· audio_url — the provider URL (may expire).
· storage_path — <user_id>/<job_id>.mp3 once we copy the file into Supabase Storage. The comment documents the expected layout — it's not enforced by the schema, but the storage RLS policy will.
· charged boolean not null default false — has the 5-credit debit already happened? This is the idempotency key for settlement.

credit_transactions — append-only ledger. Every credit movement has a row: amount (+30 for starter, −5 for generation), type (constrained to starter_grant or generation_charge), optional job_id link, human description, timestamp.

· Two unique indexes:
  · one_charge_per_job — partial unique on job_id where type='generation_charge'. Postgres will refuse a second charge row for the same job. This is a structural guarantee, not application discipline. Even if settle_job had a bug and tried to insert twice, the second insert fails.
  · one_starter_per_user — partial unique on user_id where type='starter_grant'. A user can never receive more than one starter grant, even if the signup trigger fires twice for some reason. This is exactly the "repeated account creation hooks cannot grant another 30 credits" acceptance test, enforced by the schema itself.
· Note: because type is constrained to just those two values, there is no refund or adjustment type today. That's deliberate — you can't silently credit someone back without adding a new type and reviewing every code path that trusts it.

music_generation_reservations — the pending commitment table, distinct from the ledger.

· id, user_id, amount (default 5), job_id (unique, nullable), status (active | consumed | released | expired), created_at.
· Why separate from credit_accounts.balance? Because the balance must not drop until the track actually succeeds. We need a way to promise 5 credits to an in-flight generation without debiting yet — so two concurrent requests don't both spend the same 5 credits. The reservation is that promise.
· job_id unique — a job can be attached to at most one reservation, and (via the FK) a reservation can point to at most one job. This is the anti-double-count constraint: you can never have two reservations pointing at the same job.
· status='consumed' when settled-as-success, 'released' when the provider failed to start (or the job failed), 'expired' when the reservation was never attached and the clock ran out.

---

2. Row Level Security — who can read/write what

RLS is enabled on all five tables. The rules:

· Owner can read their own rows on profiles, credit_accounts, credit_transactions, music_generation_jobs. So the browser can display the user's balance, transaction history, and completed jobs — but only their own. A query for someone else's user_id returns zero rows.
· Owner can update their own profile (display name). Nothing else.
· music_generation_reservations has no policies at all — the client has zero access. Users cannot even see reservations, which is fine; they're an implementation detail.

Then the critical explicit revokes:

```sql
revoke insert, update, delete on public.credit_accounts, public.credit_transactions,
  public.music_generation_jobs, public.music_generation_reservations from anon, authenticated;
```

Even though RLS alone would block a client INSERT into credit_accounts (there's no INSERT policy, and the default is deny), this double-locks it: the SQL role authenticated has no INSERT/UPDATE/DELETE privilege on these tables at the Postgres privilege level, regardless of RLS. A browser client cannot:

· Set its own balance to 1000000.
· Insert a starter_grant transaction.
· Mark a job succeeded to fake a track.
· Insert or modify reservations.

The only path to mutate credits or jobs is through the SECURITY DEFINER functions in the next section.

---

3. handle_new_user() — the signup hook

```sql
create or replace function public.handle_new_user()
returns trigger language plpgsql security definer set search_path = public as $$
declare granted boolean;
begin
  insert into public.profiles(user_id, display_name)
  values (new.id, coalesce(new.raw_user_meta_data->>'display_name', split_part(new.email,'@',1)))
  on conflict (user_id) do nothing;

  insert into public.credit_accounts(user_id, balance, starter_granted)
  values (new.id, 30, true)
  on conflict (user_id) do nothing
  returning true into granted;

  if granted then
    insert into public.credit_transactions(user_id, amount, type, description)
    values (new.id, 30, 'starter_grant', 'Welcome credits')
    on conflict do nothing;
  end if;
  return new;
end $$;

create trigger on_auth_user_created after insert on auth.users
  for each row execute function public.handle_new_user();
```

AFTER INSERT ON auth.users — fires whenever Supabase Auth creates a user. The SECURITY DEFINER + search_path = public combination is important: it means the trigger runs with the definer's (postgres superuser's) rights, not the caller's, so it can write to credit_accounts even though authenticated can't. search_path = public pins the resolution of public.profiles etc. so an attacker who could otherwise manipulate search_path cannot redirect the function to a table they control.

The idempotency chain:

1. insert ... on conflict do nothing — if the profile row already exists (e.g. re-run), do nothing.
2. Same for credit_accounts. The returning true into granted returns true only if a new row was actually inserted. If a row existed and the insert was a no-op, granted stays NULL (falsy).
3. Only if granted is true do we write the starter-grant transaction. That insert also has on conflict do nothing — a second safety net behind the one_starter_per_user unique index.

Result: the trigger can fire ten times for the same user (retried signup, race conditions, manual re-triggers) and the user still has exactly 30 credits and exactly one starter_grant transaction. This is the acceptance test "repeated account creation hooks cannot grant another 30 credits to the same account" — proven by schema, not by prayer.

---

4. reserve_credits() — the concurrency safety net

This is the function the spec calls out as "the known unfinished area." Here's what it does and why each line matters.

```sql
create or replace function public.reserve_credits(p_user uuid, p_cost integer default 5)
returns uuid language plpgsql security definer set search_path = public as $$
declare bal integer; held integer; rid uuid;
begin
  select balance into bal from public.credit_accounts where user_id = p_user for update;
  if bal is null then raise exception 'no_account'; end if;
  ...
```

select balance ... for update — this takes a row-level write lock on that user's credit_accounts row for the duration of the transaction. If two requests from the same user arrive at the same millisecond:

· Request A takes the lock, reads balance = 5, computes held, sees only 5 available, is allowed to reserve 5, inserts a reservation, commits, releases the lock.
· Request B then gets the lock, reads balance = 5 and sees A's reservation in the held calculation, sees 5 - 5 = 0 < 5, and raises insufficient_credits.

Requests are serialized per user. There is no window where both requests see the same "available" balance. This is the entire concurrency story — Postgres row-level locking gives it to us for free, and for update is the instruction that activates it.

Now the held computation:

```sql
  select coalesce(sum(amount),0) into held
    from public.music_generation_reservations
    where user_id = p_user and status = 'active';
  held := held + 5 * (
    select count(*) from public.music_generation_jobs j
    where j.user_id = p_user and j.status in ('pending','processing') and not j.charged
      and not exists (select 1 from public.music_generation_reservations r where r.job_id = j.id));
```

held is: the sum of all active reservations (attached or not) plus a defensive count of in-flight jobs that don't yet have a reservation row.

Why the second part? Consider: the server calls reserve_credits (creates a reservation), then calls Replicate (gets a prediction id), then needs to create the job row and attach it to the reservation via attach_reservation. If the server crashes between creating the job and attaching the reservation, you'd have a job in pending/processing with no reservation pointing at it — a state where the credits are committed but no reservation counts them. The not exists subquery catches that case and counts it as 5 committed credits anyway.

The not exists (select ... where r.job_id = j.id) clause is what prevents double-counting: if a job is attached to a reservation, it was already counted via sum(amount) above — we must not count its 5 credits again via the orphan-job branch. This is the spec's "avoid counting attached reservations and their jobs twice" requirement, enforced by the query structure.

The gate:

```sql
  if bal - held < p_cost then raise exception 'insufficient_credits'; end if;
```

balance − already-committed is the user's spendable amount. If that's less than the 5 required, reject. Note this uses held from before we insert our own reservation, so the check is "can I add 5 to the commitments?" — correct.

Then the insert returns the reservation id. No balance is modified by this function. The balance stays at 30 while three reservations of 5 each are active — but the held calculation ensures a fourth request would be refused. Only successful settlement (below) debits the balance.

---

5. Reservation lifecycle helpers

attach_reservation(p_res, p_job)

```sql
update public.music_generation_reservations set job_id = p_job
where id = p_res and status = 'active' and job_id is null;
```

Links a reservation to its job once the provider has confirmed the generation. The job_id is null clause makes this idempotent — attaching twice is a no-op the second time (the WHERE clause matches zero rows). The job_id unique constraint on the table means two reservations can't point at one job.

release_reservation(p_res)

```sql
update public.music_generation_reservations set status = 'released'
where id = p_res and status = 'active';
```

Called when the provider definitively fails to start (a 4xx/5xx from Replicate's create endpoint, not a timeout or network blip). The reservation is marked released, so the next reserve_credits call no longer counts it in held. The user's credits are effectively available again. No transaction row is written because there was never a debit.

expire_stale_reservations(p_minutes default 10)

```sql
update public.music_generation_reservations set status = 'expired'
where status = 'active' and job_id is null
  and created_at < now() - make_interval(mins => p_minutes);
```

The and job_id is null is the crucial safety clause. A reservation with a job_id points at a real in-flight job — that job may legitimately take 3+ minutes for Replicate to finish. Expiring it would delete the commitment tracking and let the user over-reserve. The spec says "Never expire a valid attached job simply because it is still processing" — this clause is the enforcement. Only reservations that never got attached to a job and are older than 10 minutes are expired; those are the ones where the server crashed after reserving but before calling the provider.

---

6. settle_job() — the settlement path

This is called only after the server has verified the terminal result from the provider. Never from the browser. Here's what it does:

```sql
select * into j from public.music_generation_jobs where id = p_job for update;
if j.id is null then raise exception 'job_not_found'; end if;
if j.status in ('succeeded','failed') then return; end if;
```

· for update — locks the job row. If two settle calls race (web poll and a background job both see the track succeed at the same moment), the first one runs to completion, the second one sees status is now terminal and returns early. Idempotency under concurrency.
· Early return on terminal status: this is the "repeated settlement of one track — no additional deduction" guarantee. A second call is a no-op.

Success branch:

```sql
if p_succeeded then
  if p_audio_url is null then raise exception 'missing_audio'; end if;
  perform 1 from public.credit_accounts where user_id = j.user_id for update;
  update public.credit_accounts set balance = balance - 5, updated_at = now()
    where user_id = j.user_id;
  insert into public.credit_transactions(user_id, amount, type, job_id, description)
    values (j.user_id, -5, 'generation_charge', j.id, 'Completed track');
  update public.music_generation_jobs
    set status='succeeded', audio_url=p_audio_url, charged=true, updated_at=now() where id=j.id;
  update public.music_generation_reservations set status='consumed'
    where job_id=j.id and status='active';
```

· p_audio_url is null → raise — we refuse to mark a job succeeded without usable audio. This is the "never display a completed-track card until the provider has returned a valid audio result" rule enforced at the DB.
· perform 1 from credit_accounts ... for update — takes the account lock before debiting. The user might have a concurrent reserve_credits in flight; the lock ensures ordering.
· balance = balance - 5 — the actual debit. The check (balance >= 0) constraint on credit_accounts will abort the transaction if this would go negative, which cannot happen if reservation logic is correct, but is the ultimate safety net.
· Insert the generation_charge transaction. The one_charge_per_job unique index makes it impossible to insert two.
· Mark job succeeded, charged=true. charged is now redundant with the transaction row, but it's a cheap direct flag that other queries can read without joining credit_transactions.
· Mark the reservation consumed — no longer counted in held.

Failure branch:

```sql
else
  update public.music_generation_jobs set status='failed', updated_at=now() where id=j.id;
  update public.music_generation_reservations set status='released'
    where job_id=j.id and status='active';
end if;
```

· Job → failed.
· Reservation → released.
· No transaction row, no debit. Zero credits charged. This is the "failed generation — 0 credits" rule.

---

7. Privilege lockdown — the last piece

```sql
revoke all on function public.reserve_credits(uuid,integer), public.attach_reservation(uuid,uuid),
  public.release_reservation(uuid), public.expire_stale_reservations(integer),
  public.settle_job(uuid,boolean,text) from public, anon, authenticated;
grant execute on function public.reserve_credits(uuid,integer), public.attach_reservation(uuid,uuid),
  public.release_reservation(uuid), public.expire_stale_reservations(integer),
  public.settle_job(uuid,boolean,text) to service_role;
```

The functions are SECURITY DEFINER (they run with the privileges of the function owner — likely postgres), which is necessary because they touch credit_accounts and credit_transactions that authenticated cannot write to. But that also makes them dangerous if callable from the browser: a malicious client could call settle_job with a fake p_succeeded = true and a fake audio_url and grant itself a "success" without the provider ever finishing.

Two protections:

1. revoke all ... from public, anon, authenticated — no client role can execute these functions.
2. grant execute ... to service_role — only the service-role key (server-only, never shipped to browser) can call them.

So the only way to call settle_job is from your server-side code (Edge Function, Node server) that has the service-role key. The browser cannot. A malicious browser extension that extracted the anon key still cannot call these functions. That is the entire reason the spec insists on "server-only functions for privileged operations" — this is what that looks like at the SQL layer.

---

8. What this file does not do (and where the rest of the app must)

The SQL migration is only the DB layer. Several behaviours must be enforced by the server code that calls these functions, and are outside the scope of this file:

· p_user must come from the verified session. reserve_credits accepts p_user as an argument — a malicious server could pass someone else's user_id. The server (Edge Function) must derive p_user from auth.getUser() on the request's JWT, never from the request body. This is a server-code obligation the SQL cannot enforce.
· settle_job must only be called after the provider confirms. The function trusts its p_succeeded argument. The server must call the provider, verify the response, and only then call settle_job. A bug there could let a client claim success — but the client can't call settle_job directly, so the surface is the server's provider-verification logic.
· expire_stale_reservations must be called periodically. Nothing in this file runs it. You need a cron job (Supabase pg_cron, or a scheduled Edge Function) to run it every few minutes. Otherwise an abandoned reservation sits active forever and permanently reduces the user's spendable balance by 5. This is a "must-do" for production.
· No payment / withdrawal / refund path. The type constraint has only starter_grant and generation_charge — deliberately. If you ever need to manually adjust a balance, you'll add a new type, review every code path that reads type, and decide whether to allow it in the client.
· No admin / audit columns. No created_by, no reason field on transactions beyond description — sufficient for now, add later.
· No storage RLS. The file creates the storage_path column but does not create the music-library bucket or its owner-only storage policy. That's a separate concern (usually a separate migration or Supabase Dashboard action).

---

9. How the pieces fit together at runtime

The happy-path call sequence that this schema expects:

1. User signs up → on_auth_user_created fires handle_new_user → profile created, credit_accounts row with balance=30, starter_granted=true, one starter_grant transaction. User has 30 credits.
2. User clicks Gene