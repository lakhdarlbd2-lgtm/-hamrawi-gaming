# HAMRAWI _ GAMING — Owner setup

The owner dashboard is available at `/admin.html`.

## 1. Create your account
In Supabase Dashboard, open Authentication → Users and create/sign up with the email you will use to administer the site.

## 2. Promote your own account to owner
Open SQL Editor and run this statement after replacing the email with the exact email of your account:

```sql
update public.profiles
set role = 'owner'
where id = (
  select id
  from auth.users
  where lower(email) = lower('YOUR-LOGIN-EMAIL@example.com')
);

select id, display_name, role
from public.profiles
where role = 'owner';
```

Check that exactly your account is shown as owner. Do not promote another account unless you intend to grant it full owner privileges.

## 3. Open the dashboard
Visit `https://hamrawi-gaming-tuz5.vercel.app/admin.html`.

Open the dashboard and enter:
- Project URL: `https://jcsvzezgzlocezhigtiy.supabase.co`
- The project's public **publishable** key (or legacy public anon key) from Supabase → Project Settings → API Keys.

Never enter a `service_role` key or any secret key in the website.

Then sign in with the Supabase account you promoted to owner.

## Current dashboard functions
- Secure email/password sign-in and role check using `profiles.role`.
- View, accept, reject, or return join requests to pending.
- Create, edit, publish, unpublish (draft), and delete projects.

The public join form on the homepage is still a local-preview form and is not yet connected to `join_requests`. Member chat and member-role management are not included yet. Do not treat these features as live until their database policies and end-to-end tests are completed.
