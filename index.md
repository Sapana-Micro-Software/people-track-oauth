---
layout: default
title: People Track OAuth
---

# People Track OAuth redirect

This site is the **Authorized redirect URL** for the People Track app when using LinkedIn (HTTPS only).

- **Callback URL:** [linkedin-callback.html]({{ site.baseurl }}/linkedin-callback.html)  
  Add this exact URL in LinkedIn Developer Portal → Auth → Authorized redirect URLs:
  `https://OWNER.github.io/people-track-oauth/linkedin-callback.html`

You don’t need to visit this page directly; the app uses it during sign-in.
