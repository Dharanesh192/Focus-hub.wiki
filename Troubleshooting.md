<html><head></head><body>

<h2>Google login</h2>

Symptom | Real cause | Fix
-- | -- | --
Google shows Error 400: redirect_uri_mismatch | The Supabase callback URL is missing or differs in Google Cloud | Copy the callback URL from the Supabase Google provider page into Google's Authorized redirect URIs, character for character
Google shows Access blocked: app not verified or 403 access_denied | Consent screen is in Testing and your account is not a test user | Add the account as a test user, or publish the app
Login finishes but lands on localhost or the wrong page | redirectTo is not on Supabase's allow-list, so Supabase fell back to the Site URL | Add the URL (or a /** wildcard) under Redirect URLs and set the Site URL to production
Mobile: browser never returns to the app | Scheme/host mismatch between Dart, manifest/plist and Supabase, or an underscore in the scheme | Make all three identical and use hyphens, not underscores
Login works but no startup sync after reload | Only signedIn is handled, but web reload fires initialSession | Handle AuthChangeEvent.initialSession in the auth listener


<h2>Debug tools</h2>
<ul>
<li><strong>Supabase → Logs → Auth</strong> shows each login attempt and its error.</li>
<li><strong>Supabase → Logs → Postgres</strong> shows RLS rejections.</li>
<li>Browser <strong>DevTools → Network</strong>: filter by <code>supabase.co</code> to see the exact request, status code and response body.</li>
<li>Run <code>flutter analyze</code> before each commit.</li>
</ul></body></html>