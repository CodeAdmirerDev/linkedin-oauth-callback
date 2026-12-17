# LinkedIn OAuth callback

This repository hosts the static return page for Code Admirer's LinkedIn publisher. Only the desktop application validates the returned state and exchanges the authorization code. The page has no scripts, forms, analytics or third-party assets.

## Publish once

1. Open [Settings → Pages](https://github.com/CodeAdmirerDev/linkedin-oauth-callback/settings/pages). Choose **Deploy from a branch**, **main**, **/ (root)** and **Save**.
2. Wait for deployment and open [the callback](https://codeadmirerdev.github.io/linkedin-oauth-callback/) without any query parameters. Check that it displays **Finish signing in on your computer**.
3. In [LinkedIn Developers](https://www.linkedin.com/developers/apps), select the app used for authentication. Go to **Auth → OAuth 2.0 settings → Authorized redirect URLs**, add the following exact address and save. Preserve any other active URLs.

```text
https://codeadmirerdev.github.io/linkedin-oauth-callback/
```

## Connect a profile

Enter the address above at the desktop application's registered callback prompt. Each member signs in separately. After consent, copy the full browser address to the application's masked return window only. A direct visit just displays instructions.

This repository is public. Keep all credentials, private configuration, returned URLs and member data out of its files and issues. The host receives the URL when the browser loads the page. Keep control of the site and remove the redirect from LinkedIn before retiring it.
