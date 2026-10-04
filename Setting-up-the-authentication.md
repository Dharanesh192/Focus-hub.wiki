<html><head></head><body><h1>Google Auth Setup (Google Cloud + Supabase)</h1>
<h2>How the login flow works</h2>
<pre><code>1. App calls supabase.auth.signInWithOAuth(google, redirectTo: &lt;your app URL&gt;)
2. Browser goes to Supabase  →  Supabase redirects to Google's consent screen
3. User approves  →  Google redirects to  https://&lt;PROJECT_REF&gt;.supabase.co/auth/v1/callback
4. Supabase creates/updates the user and issues a session (JWT)
5. Supabase redirects back to your redirectTo URL
6. supabase_flutter reads the session from the URL → onAuthStateChange fires
</code></pre>
<p>Three different URLs are involved. Mixing them up is the number one cause of login errors:</p>

URL | Where it is configured | Purpose
-- | -- | --
Supabase callback https://<PROJECT_REF>.supabase.co/auth/v1/callback | Google Cloud → Authorized redirect URIs | Google sends the user here after approval
Your app URL (for example https://your-app.vercel.app) | Google Cloud → Authorized JavaScript origins | Which website origin may start the flow
redirectTo URL(s) | Supabase → Authentication → URL Configuration → Redirect URLs | Where Supabase may send the user back to (allow-list)


<p>The Site URL is the fallback. If a <code>redirectTo</code> is <em>not</em> on the allow-list, Supabase silently sends the user to the Site URL instead. That is why a login can "work" but land on the wrong page.</p>
<h2>Part C: The Flutter code</h2>
<pre><code class="language-dart">await Supabase.instance.client.auth.signInWithOAuth(
  OAuthProvider.google,
  redirectTo: kIsWeb
      ? '${Uri.base.origin}/'                 // web: come back to the same site
      : 'io.supabase.focushub://login-callback', // mobile: deep link
);
</code></pre>
<ul>
<li><code>Uri.base.origin</code> automatically gives <code>localhost:PORT</code> in development and the real domain in production, so one line works everywhere. Both must be on the Redirect URLs allow-list.</li>
<li>On mobile the custom scheme must also be declared in <code>AndroidManifest.xml</code> (intent-filter) and <code>Info.plist</code> (<code>CFBundleURLSchemes</code>), and must match the code <strong>character for character</strong>.</li>
<li>Avoid underscores in a custom scheme or host (<code>my_app://</code>). Google's redirect handling mangles them and the allow-list check fails. Use hyphens or dots.</li>
<li>Use <strong>one</strong> redirect string across the whole project. Define it once as a constant and reuse it everywhere you call <code>signInWithOAuth</code>.</li>
</ul>
<h2>Part D: Listening for the result</h2>
<pre><code class="language-dart">supabase.auth.onAuthStateChange.listen((data) {
  switch (data.event) {
    case AuthChangeEvent.initialSession: // app start / page reload, may or may not have a session
    case AuthChangeEvent.signedIn:       // just logged in
    case AuthChangeEvent.tokenRefreshed: // JWT silently renewed (about hourly)
    case AuthChangeEvent.signedOut:      // logged out
      break;
    default:
  }
});
</code></pre>
<p>On Flutter Web the OAuth redirect reloads the page, so the first event you see is usually <code>initialSession</code>, <strong>not</strong> <code>signedIn</code>. Handle both, or startup sync will not run after login.</p>
<h2>Verifying it works</h2>
<ol>
<li>Run the app and click login. You should see Google's account picker.</li>
<li>After approving you are returned to the app and the avatar appears (<code>user.userMetadata['avatar_url']</code>).</li>
<li>In Supabase: <strong>Authentication → Users</strong> shows the new user with provider <em>Google</em>.</li>
<li>Add a task and check that the row appears in <code>focus_hub</code> with your <code>User_id</code>.</li>
</ol></body></html># Google Auth Setup (Google Cloud + Supabase)

## How the login flow works

```
1. App calls supabase.auth.signInWithOAuth(google, redirectTo: <your app URL>)
2. Browser goes to Supabase  →  Supabase redirects to Google's consent screen
3. User approves  →  Google redirects to  https://<PROJECT_REF>.supabase.co/auth/v1/callback
4. Supabase creates/updates the user and issues a session (JWT)
5. Supabase redirects back to your redirectTo URL
6. supabase_flutter reads the session from the URL → onAuthStateChange fires
```

Three different URLs are involved. Mixing them up is the number one cause of login errors:

| URL | Where it is configured | Purpose |
|-----|------------------------|---------|
| Supabase callback `https://<PROJECT_REF>.supabase.co/auth/v1/callback` | **Google Cloud** → Authorized redirect URIs | Google sends the user here after approval |
| Your app URL (for example `https://your-app.vercel.app`) | **Google Cloud** → Authorized JavaScript origins | Which website origin may start the flow |
| `redirectTo` URL(s) | **Supabase** → Authentication → URL Configuration → Redirect URLs | Where Supabase may send the user back to (allow-list) |

## Part A: [Google Cloud Console](https://console.cloud.google.com/)

1. Open [Google Cloud Console](https://console.cloud.google.com) and create a project (or pick one).
2. Open **Google Auth Platform** (older UI: *APIs & Services → OAuth consent screen*) and configure:
   - **Branding:** app name, support email, developer contact email.
   - **Audience:** *External*.
   - **Data access (scopes):** only `openid`, `.../auth/userinfo.email`, `.../auth/userinfo.profile`. These are non-sensitive, so no Google verification review is needed.
3. Create the client: **Clients → Create client → Application type: Web application**.
   - **Authorized JavaScript origins**
     - `https://your-app.vercel.app`
     - `http://localhost:3000` (use the port you run Flutter on)
   - **Authorized redirect URIs**
     - `https://<PROJECT_REF>.supabase.co/auth/v1/callback`
4. Click **Create** and copy the **Client ID** and **Client Secret**.

> **Testing vs. In production:** a new consent screen starts in *Testing*, where only listed test users can log in. Add your own Gmail as a test user, or publish the app to *In production* so anyone can sign in. With only basic scopes, publishing needs no review.

> **Secret handling:** the Client Secret goes only into the Supabase dashboard. Never commit it to the repo or put it in Flutter code.

## Part B: Supabase dashboard

1. **Authentication → Sign In / Providers → Google** (the menu label has moved over time; look for *Providers*).
2. Toggle **Enable Sign in with Google**.
3. Paste the **Client ID** and **Client Secret** from Part A.
4. The page shows the **Callback URL**. Confirm it is exactly what you put in Google's *Authorized redirect URIs*.
5. Save.

Then set URLs under **Authentication → URL Configuration**:

| Field | Value |
|-------|-------|
| **Site URL** | Your production URL, for example `https://your-app.vercel.app` (never `localhost` in production) |
| **Redirect URLs** | `https://your-app.vercel.app/**`, `http://localhost:3000/**`, and for mobile `io.supabase.focushub://login-callback` |

The Site URL is the fallback. If a `redirectTo` is *not* on the allow-list, Supabase silently sends the user to the Site URL instead. That is why a login can "work" but land on the wrong page.

## Part C: The Flutter code

```dart
await Supabase.instance.client.auth.signInWithOAuth(
  OAuthProvider.google,
  redirectTo: kIsWeb
      ? '${Uri.base.origin}/'                 // web: come back to the same site
      : 'io.supabase.focushub://login-callback', // mobile: deep link
);
```

- `Uri.base.origin` automatically gives `localhost:PORT` in development and the real domain in production, so one line works everywhere. Both must be on the Redirect URLs allow-list.
- On mobile the custom scheme must also be declared in `AndroidManifest.xml` (intent-filter) and `Info.plist` (`CFBundleURLSchemes`), and must match the code **character for character**.
- Avoid underscores in a custom scheme or host (`my_app://`). Google's redirect handling mangles them and the allow-list check fails. Use hyphens or dots.
- Use **one** redirect string across the whole project. Define it once as a constant and reuse it everywhere you call `signInWithOAuth`.

## Part D: Listening for the result

```dart
supabase.auth.onAuthStateChange.listen((data) {
  switch (data.event) {
    case AuthChangeEvent.initialSession: // app start / page reload, may or may not have a session
    case AuthChangeEvent.signedIn:       // just logged in
    case AuthChangeEvent.tokenRefreshed: // JWT silently renewed (about hourly)
    case AuthChangeEvent.signedOut:      // logged out
      break;
    default:
  }
});
```

On Flutter Web the OAuth redirect reloads the page, so the first event you see is usually `initialSession`, **not** `signedIn`. Handle both, or startup sync will not run after login.

## Verifying it works

1. Run the app and click login. You should see Google's account picker.
2. After approving you are returned to the app and the avatar appears (`user.userMetadata['avatar_url']`).
3. In Supabase: **Authentication → Users** shows the new user with provider *Google*.
4. Add a task and check that the row appears in `focus_hub` with your `User_id`.