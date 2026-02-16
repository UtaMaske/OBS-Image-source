OBS OVERLAY (Supabase Storage + Auth)

FILES
- host.html    (login + upload + choose active image)
- overlay.html (OBS browser source; shows active image)
- js/config.js (add your Supabase URL + anon key)
- css/style.css (styling)

SUPABASE SETUP (recommended)

1) Storage bucket
- name: obs-images
- public: ON  (so OBS can fetch the image without login)

2) Table
Run in SQL editor:

create table if not exists public.obs_channels (
  channel text primary key,
  active_path text,
  updated_at timestamptz default now()
);

create or replace function public.touch_updated_at()
returns trigger language plpgsql as $$
begin
  new.updated_at = now();
  return new;
end $$;

drop trigger if exists trg_obs_channels_updated on public.obs_channels;
create trigger trg_obs_channels_updated
before update on public.obs_channels
for each row execute function public.touch_updated_at();

insert into public.obs_channels (channel, active_path)
values ('default', null)
on conflict (channel) do nothing;

3) RLS policies for obs_channels
Overlay must be able to READ publicly.
Host must be authenticated to INSERT/UPDATE.

alter table public.obs_channels enable row level security;

drop policy if exists "public read" on public.obs_channels;
create policy "public read"
on public.obs_channels for select
using (true);

drop policy if exists "auth write" on public.obs_channels;
create policy "auth write"
on public.obs_channels for insert
with check (auth.role() = 'authenticated');

drop policy if exists "auth update" on public.obs_channels;
create policy "auth update"
on public.obs_channels for update
using (auth.role() = 'authenticated')
with check (auth.role() = 'authenticated');

4) Storage policies (optional but recommended)
If bucket is public, anyone can READ objects (fine for OBS).
But you should restrict uploads to authenticated users.

In SQL editor:

-- Storage uses the table: storage.objects
-- Allow public read for this bucket
create policy "Public read obs-images"
on storage.objects for select
using (bucket_id = 'obs-images');

-- Allow only authenticated users to upload into obs-images
create policy "Auth upload obs-images"
on storage.objects for insert
with check (bucket_id = 'obs-images' and auth.role() = 'authenticated');

-- Optional: allow authenticated users to delete/update (if you add delete UI later)
create policy "Auth update obs-images"
on storage.objects for update
using (bucket_id = 'obs-images' and auth.role() = 'authenticated')
with check (bucket_id = 'obs-images' and auth.role() = 'authenticated');

create policy "Auth delete obs-images"
on storage.objects for delete
using (bucket_id = 'obs-images' and auth.role() = 'authenticated');

If you already have policies, adjust instead of duplicating.

USAGE
1) Put Supabase keys into js/config.js
2) Host these files on Cloudflare Pages / Netlify / Vercel / GitHub Pages
3) Create a user (either via host.html Sign Up or Supabase Auth dashboard)
4) Login on /host.html
5) In OBS Browser Source:
   /overlay.html?channel=default

Multi channel:
- host: set channel field to "meme"
- OBS:  /overlay.html?channel=meme
