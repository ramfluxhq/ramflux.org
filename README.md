# ramflux.org

The Ramflux website, served via GitHub Pages at https://ramflux.org.

This branch holds the built static site. Nothing here is edited by hand except
this README, `CNAME` and `.nojekyll`.

- `/`, `/zh/` — home page, English and Chinese
- `/docs/`, `/docs/zh/` — documentation
- `/privacy.html`, `/zh/privacy.html` — privacy policy
- `/terms.html`, `/zh/terms.html` — terms of use, community safety and EU DSA
- `/account-deletion.html`, `/zh/account-deletion.html` — account deletion guide
- `/support.html`, `/zh/support.html` — support and security disclosure
- `/.well-known/security.txt` — RFC 9116 security contact
- `/zh.html` — redirect to `/zh/` for older links

To preview locally, serve the folder with any static server, for example:

    python3 -m http.server 8080 --bind 127.0.0.1
