<html><head></head><body>

## How the login flow works
 
Supabase collects the user's details **during the login itself**, on Supabase's server, after the user approves on Google's screen. The Flutter app never talks to Google directly.
 
### The sequence
 
1. **The app starts login.** `signInWithOAuth` sends the browser to Supabase, and Supabase redirects to Google. The request carries your Client ID and asks for `openid`, `email` and `profile`.
2. **The user approves** on Google's consent screen.
3. **Google redirects to Supabase's callback URL**, `https://<PROJECT_REF>.supabase.co/auth/v1/callback`, with a short-lived, one-time `code`. The code contains no user data.
4. **Supabase's server exchanges the code with Google**, sending the code plus your **Client ID and Client Secret**. Google returns tokens, including an ID token that contains the user's identity.
5. **Supabase reads the profile** from those tokens: Google user id, email, whether the email is verified, name and picture.
6. **Supabase saves the user** in two tables of the private `auth` schema:
   - `auth.users` holds the user's `id` (a UUID), `email` and `raw_user_meta_data`. That JSON contains `full_name`, `avatar_url` and similar fields.
   - `auth.identities` links that user to the Google account.
7. **Supabase issues a session**, which is a JWT plus a refresh token, and redirects back to your `redirectTo` URL. `supabase_flutter` stores the session in the browser and fires `onAuthStateChange`.
The Client Secret is used in step 4. That step must happen on a server, so the secret belongs only in the Supabase dashboard, never in browser or Flutter code.
 
### First login vs. later logins
 
- **First login:** a new row is created in `auth.users`, with a new UUID.
- **Later logins:** Supabase finds the existing user and signs them in with the same `id`. The profile fields are typically refreshed, so a changed Google photo shows up on the next login.
This matters for Focus Hub because `User_id` in `focus_hub` is that UUID. It is how Row Level Security ties tasks to a person.

## Part A: Google Cloud Console

1. Open [Google Cloud Console](https://console.cloud.google.com) and create a project (or pick one).
2. Open **Google Auth Platform** (`APIs & Services → OAuth consent screen`) and configure the following tabs:
   - **Branding tab :** 
        - App name
        - support email
        - Add the application [home, privacy poilcy, terms and condition] page URL
        - Add the domain name and register your domain Google search console
        - Developer contact email.

   - **Audience tab :**
        - External.

   -  **client tab :**
        - Go to the **Create client** and select Application type as Web application.
        - Give a name the `clientID` then
        - Add the **authorized JavaScript origins**
            - `https://your-app.vercel.app` (Your apps URL)
            - `https://tvmzihkedajzixziyjhc.supabase.co` (Your supabase URL)
            - `http://localhost:3000` (use this port you run Flutter on)
        - Then **authorized redirect URIs**
            - `https://tvmzihkedajzixziyjhc.supabase.co/auth/v1/callback` (Google will redirect app to this URL)
        - click **Create** 
        - Finally copy the **Client ID** and create a **Client Secret** and copy them immediately.
        - Don't share your `client ID and client Secret` this only goes only into the Supabase dashboard. Never commit it to the repo or put it in Flutter code.

   - **Data access tab :**
        - Click the `Add or remove scopes` then select this three.
        - `openid`
        - `.../auth/userinfo.email`
        -  `.../auth/userinfo.profile`
        - These are non-sensitive, so no Google verification review is needed.

> **Testing vs. In production:** a new consent screen starts in **Testing**, where only listed test users can log in. Add your own Gmail as a test user, or publish the app to **In production** so anyone can sign in. With only basic scopes, publishing needs no review.

## Part B: Supabase dashboard

- **Authentication → Sign In / Providers → Google** (the menu label has moved over time; look for *Providers*).
- Toggle **Enable Sign in with Google**.
- Paste your **Client ID** and **Client Secret** from the google cloud console.
- The page will shows the **Callback URL** copy that and this is exactly what you going to put in Google's **Authorized redirect URIs**.
- Then press `save`.

Then set URLs under **Authentication → URL Configuration**:

| Field | Value |
|-------|-------|
| **Site URL** | Your production URL, for example `https://your-app.vercel.app` (never `localhost` in production) |
| **Redirect URLs** | `https://your-app.vercel.app/**`, `http://localhost:3000/**`, and for mobile `io.supabase.focushub://login-callback` |

> The Site URL is the fallback. If a `redirectTo` is *not* on the allow-list, Supabase silently sends the user to the Site URL instead. That is why a login can "work" but land on the wrong page.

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

- On Flutter Web the OAuth redirect reloads the page, so the first event you see is usually `initialSession`, **not** `signedIn`. Handle both, or startup sync will not run after login. **This are explained in the code base**