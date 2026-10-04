## Create the project

- Go to the Supabase dashboard → <strong>New project</strong>.
- Pick a name and a strong database password and the region nearest your users.
- Wait for provisioning to finish. Note the **Project URL** (`https://tvmzihkedajzixziyjhc.supabase.co`) will be something like this

> **Key naming:** Supabase is moving from the legacy `anon` JWT key to the new `sb_publishable_...` key. Both are **public client keys**. The **secret / `service_role` key must never go into the Flutter app or the repo.**

<h2>2. Create the table</h2>
<p>Open <strong>SQL Editor → New query</strong>, paste, and run.</p>
<p>The column names must match <code>TaskModel.toSupabaseMap()</code> exactly with the code, including the capital letters. Postgres folds unquoted names to lowercase, so the quotes are required.</p>
<pre><code class="language-sql">create table public.focus_hub (
  "Task_id"      uuid        primary key,
  "User_id"      uuid        not null default auth.uid()
                             references auth.users (id) on delete cascade,
  "Task_name"    text        not null,
  "Deadline"     timestamp,                    -- date-only in the UI, nullable
  "Category"     text,
  "Priority"     text        not null default 'Medium'
                             check ("Priority" in ('High', 'Medium', 'Low')),
  is_complete    boolean     not null default false,
  "Created_date" timestamptz not null default now(),
  "Updated_at"   timestamptz not null default now()
);

create index focus_hub_user_idx on public.focus_hub ("User_id");
</code></pre>

<h3>Resoning</h3>

Choice | Reason
-- | --
"Task_id" uuid primary key | The app generates the UUID with Uuid().v4(). The primary key makes upsert work: if the app gives the same Task_id means update, new Task_id means insert.
"User_id" why it references auth.users | Ties every row to a real logged-in user. on delete cascade removes their tasks if the account is deleted.
What is index on "User_id" | Every query and every RLS check filters by User_id.

<blockquote>
<p><strong>Verify against your own table.</strong> Compare the columns above with <strong>Table Editor</strong> in your project. If your existing types differ (for example <code>Dead
line</code> is <code>date</code>), keep what works. Only the <em>names</em> are a hard requirement.</p>
</blockquote>

## Enable Row Level Security (the real security boundary)
  A Flutter Web app ships its client key inside the JavaScript bundle, so anyone can read it from the browser. The key is **not** a secret. **RLS is what protects the data**. `Go to the SQL Editor`

<pre><code class="language-sql">

alter table public.focus_hub enable row level security;
create policy "Users see own tasks only"
on public.focus_hub    
for all                         
to authenticated
using ( (select auth.uid()) = "User_id" )
with check ( (select auth.uid()) = "User_id" );

</code></pre>

- <code>auth.uid()</code> this is the id from the JWT of the person making the request from the web.
- <code>using</code> this decides which existing rows you may touch and <code>with check</code> decides what you may write.
- <code>(select auth.uid())</code> instead of bare <code>auth.uid()</code> lets Postgres evaluate it once per query instead of once per row.
- The app uses <code>upsert</code>, which needs <strong>both</strong> the insert and update policies (and select for the returned row).
- `Policy` are the rules and `RLS` are like switchs that enables security check for our table.
- Even if with RLS on and no policy, <strong>nobody gets any rows</strong>. That is the safe default.

<p><strong>Test it:</strong> in the dashboard, open the Table Editor, we can see the table and one RLS policy.</p>
<h2>4. Realtime</h2>
<p>The app listens for INSERT / UPDATE / DELETE with <code>onPostgresChanges</code>. Two settings are required:</p>
<pre><code class="language-sql">-- 1. Publish the table's changes over the websocket
alter publication supabase_realtime add table public.focus_hub;

-- 2. Include the full old row in DELETE events
alter table public.focus_hub replica identity full;
</code></pre>
<p>You can also toggle the first one in <strong>Database → Publications → supabase_realtime</strong>.</p>
<p><strong>Known limits:</strong></p>
<ul>
<li>DELETE events cannot be filtered by column. The <code>User_id</code> filter in the app applies to INSERT/UPDATE only, so a DELETE payload may arrive for other users' rows. UUIDs are unguessable, so this leaks nothing useful, but the app should handle a <code>Task_id</code> it does not have locally.</li>
<li>In a DELETE payload the new record is empty. Read <code>oldRecord['Task_id']</code> directly. Do not call <code>fromSupabaseMap</code> on it, because <code>DateTime.parse(null)</code> throws.</li>
</ul>
<h2>5. Timestamps and time zones</h2>
<p><code>TaskModel</code> currently sends <code>DateTime.now().toIso8601String()</code>. For a local time this has <strong>no <code>Z</code> / offset</strong>, and Postgres reads it as UTC. Users in other time zones then get shifted values, and the <code>updatedAt.isAfter(...)</code> conflict check in <code>pullTasksFromSupabase</code> compares unlike things.</p>
<p>Recommended fix in <code>task_model.dart</code>:</p>
<pre><code class="language-dart">'Created_date': createdAt.toUtc().toIso8601String(),
'Updated_at':   updatedAt.toUtc().toIso8601String(),
</code></pre>
<p>and when reading, convert back with <code>DateTime.parse(row['Updated_at']).toLocal()</code>. Keep <code>Deadline</code> as a plain local date, because it is a calendar day, not an instant.</p>
<h2>6. Quick verification checklist</h2>
<ul>
<li>[ ] Table <code>focus_hub</code> exists with the exact column names</li>
<li>[ ] RLS is <strong>enabled</strong> and four policies exist</li>
<li>[ ] Table is in the <code>supabase_realtime</code> publication</li>
<li>[ ] <code>replica identity full</code> is set</li>
<li>[ ] You can insert a row from the app while logged in and see it in the Table Editor</li>
<li>[ ] A second browser tab shows the change without reloading</li>
</ul></body></html>