# HTTP Basics with Express: GET vs. POST and Static Files

A minimal Express 5 server for exploring how browsers talk to servers.

- [`get_form.html`](get_form.html) and [`post_form.html`](post_form.html) submit the same form with `GET` (data in the query string) and with `POST` (data in the request body). The browser's DevTools Network tab shows the difference.
- [`app.js`](app.js) serves a route and the static files in `public/` through `express.static`.

```bash
npm install
node app.js        # listens on port 80
```

Screenshots of the requests in DevTools are in [`proof/`](proof).
