# HireSwipe — PHP & MySQL

Responsive Phase 1 job-matching website based on the supplied 17-page HireSwipe Client Requirements document. Built with PHP 8+, PDO, MySQL/MariaDB, HTML, CSS and vanilla JavaScript. No framework or payment gateway is required.

## Setup (XAMPP)
1. Copy the `hireswipe` folder into `C:\xampp\htdocs\`.
2. Start Apache and MySQL in XAMPP.
3. Open phpMyAdmin (`http://localhost/phpmyadmin`). Create/import by choosing **Import** and selecting `hireswipe/database/schema.sql`. The script creates the `hireswipe` database and sample records.
4. Check `config/config.php`. Default XAMPP settings are database `hireswipe`, user `root`, blank password. Change these values for your environment.
5. Visit `http://localhost/hireswipe/public/`.
6. Ensure `public/uploads/` and its subfolders are writable by PHP. For production, move uploads outside the public web root and serve them through a controlled download endpoint.

## Demo logins
- Employer: `employer@hireswipe.test` / `password`
- Job seeker: `seeker@hireswipe.test` / `password`

The demo seeker has a placeholder CV file; upload a real PDF when testing profile changes. Demo passwords are for local testing only. Change them before deployment.

## Main workflows
- Sign up → choose role → complete the role-specific, one-question-at-a-time setup wizard → Home.
- Job seeker: browse one job card, Accept/Reject; use Apply → Invited / Applied / More jobs; accept or decline invitations; open Interviews.
- Employer: post/edit/soft-delete jobs; browse candidate cards; Search → People to invite a candidate to one of your jobs; Search → Applied and Invited to review activity.
- A match (both sides interested for a job) or accepted invitation creates an interview for both roles with a generated Jitsi Meet link.
- Profile supports editing, role switching and sign out. Update Plan stores a selected plan without payment.

## Important Phase 1 assumptions / implementation notes
- Test OTP, Google OAuth, real SMS, browser push, map tile integration and real payment processing require external provider credentials and are not activated. Employer and job location address fields remain; employer coordinates are optional. Job seeker latitude/longitude fields have been removed as requested.
- The client document says candidate swipe and job swipe must work with labelled buttons; drag-to-swipe is optional.
- Job seeker onboarding no longer asks for tickets or latitude/longitude. Employer onboarding has its own company-focused wizard (company, location, industry, position, employment type, salary, hiring details and logo), separate from the job seeker wizard. A candidate swipe uses the employer's first active job as the matching job context. For a production hiring workflow, choose a job explicitly before candidate swipe (the Search → People invite flow already requires job selection).
- Subscription prices are not specified; no amounts are invented and no payment is taken.
- Jitsi links are generated automatically; the platform does not embed video calling.
- Sample data is provided for quick local testing. Password hash is PHP's standard password hash for `password`.

## Security
- Passwords use `password_hash()` / `password_verify()`.
- SQL uses PDO prepared statements.
- Mutating forms use session CSRF tokens; output is escaped with `htmlspecialchars`.
- Uploads are MIME-checked, size-limited and assigned random server-side filenames.
- Jobs are soft-deleted; users can only manage their own employer jobs and role-specific records.

## Folder structure
```
hireswipe/
├── app/                  # bootstrap, helpers, shared layout
├── config/               # database configuration (edit config.php)
├── database/schema.sql   # complete schema + reference lists + sample data
├── public/               # web document root / entry point
│   ├── assets/           # CSS and JavaScript
│   ├── uploads/          # uploaded logos, profile images and CVs
│   └── index.php         # routes and application workflows
└── README.md
```

For production, configure the web server document root to `hireswipe/public`, disable directory listing, enforce HTTPS, set PHP upload limits, and move secrets to environment-specific configuration. Review and harden access control before public deployment.
