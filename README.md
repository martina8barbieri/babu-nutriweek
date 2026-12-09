# Babu NutriWeek

## Configurare l'accesso condiviso

L'app usa Supabase Auth per l'accesso con email e password. Non contiene una
password incorporata e non offre la registrazione pubblica: create i due
account autorizzati da usare sui vostri dispositivi.

1. In Supabase, abilitate l'accesso Email e disabilitate le registrazioni
   pubbliche (Authentication → Providers / Sign In).
2. Da Authentication → Users, create i due account e annotate entrambi gli
   UUID. Nel login dell'app, il campo “Username” corrisponde all'email del
   rispettivo account Supabase; ognuno usa la propria password.
3. Nel SQL Editor, create prima la tabella usata dall'app:

```sql
create table if not exists public.app_state (
  id text primary key,
  data jsonb not null,
  updated_at timestamptz not null default now()
);
```

4. Nel SQL Editor, eseguite lo script seguente sostituendo
   `INSERIRE_UUID_1` e `INSERIRE_UUID_2` con gli UUID dei due account. Lo script abilita RLS,
   revoca l'accesso anonimo e sostituisce le policy esistenti sulla tabella
   `public.app_state`.

```sql
alter table public.app_state enable row level security;
revoke all on table public.app_state from anon, public;
grant select, insert, update on table public.app_state to authenticated;

do $$
declare
  policy_row record;
begin
  for policy_row in
    select policyname
    from pg_policies
    where schemaname = 'public' and tablename = 'app_state'
  loop
    execute format('drop policy %I on public.app_state', policy_row.policyname);
  end loop;
end;
$$;

create policy "shared account can read app state"
on public.app_state for select to authenticated
using (id = 'shared' and auth.uid() in ('INSERIRE_UUID_1'::uuid, 'INSERIRE_UUID_2'::uuid));

create policy "shared account can create app state"
on public.app_state for insert to authenticated
with check (id = 'shared' and auth.uid() in ('INSERIRE_UUID_1'::uuid, 'INSERIRE_UUID_2'::uuid));

create policy "shared account can update app state"
on public.app_state for update to authenticated
using (id = 'shared' and auth.uid() in ('INSERIRE_UUID_1'::uuid, 'INSERIRE_UUID_2'::uuid))
with check (id = 'shared' and auth.uid() in ('INSERIRE_UUID_1'::uuid, 'INSERIRE_UUID_2'::uuid));
```

5. Se la sincronizzazione in tempo reale non è già attiva, aggiungete
   `app_state` alla publication `supabase_realtime` del database.

L'URL del sito statico può restare raggiungibile, ma l'app mostra i dati solo
dopo l'accesso e le policy impediscono lettura e scrittura anonime nel
database. Per impedire anche il caricamento della pagina HTML a chi non ha
credenziali, configurate inoltre la protezione degli accessi presso il servizio
di hosting.
