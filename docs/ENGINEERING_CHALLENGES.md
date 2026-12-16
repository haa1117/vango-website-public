# Engineering Challenges

## 1. One domain for site and app

**Problem:** visitors should move from reading to using without changing address.

**Approach:** the site is served at the root and the Flutter web app under /app/, with redirects for sign-in and invitation links.

**Trade-off:** hosting rules must keep the two apart.

**Outcome:** links stay short and predictable.

## 2. A consistent look in two themes

**Problem:** light and dark versions drift apart easily.

**Approach:** colours and spacing come from design tokens in plain CSS.

**Trade-off:** tokens need discipline as pages grow.

**Outcome:** one change updates both themes.

## 3. Self-hosted fonts

**Problem:** third-party font requests add delay and share visitor data.

**Approach:** fonts are bundled with the site.

**Trade-off:** a slightly larger first download.

**Outcome:** fewer external requests.
