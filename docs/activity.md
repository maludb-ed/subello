# Activity Log

## 2026-06-07

**Prompt:** "500 error on https://subello.com/login.php"

**Actions:**
- Checked `/var/log/apache2/error.log`: PHP fatal error — `helpers/google-auth.php:8` requires `/var/www/config/google-oauth.php`, which did not exist (only `google-oauth.sample.php` was present).
- Fix: copied `config/google-oauth.sample.php` → `config/google-oauth.php` (gitignored runtime config; no code changed).
- Verified: `login.php`, `index.php`, and `register.php` all return HTTP 200.
- **Follow-up needed:** `config/google-oauth.php` still contains placeholder credentials. Google sign-in will not work until real `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` values from Google Cloud Console are filled in, with `https://subello.com/google-callback.php` registered as an authorized redirect URI.
