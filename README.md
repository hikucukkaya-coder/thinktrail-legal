# thinktrail-legal

Static site for ThinkTrail's public legal pages. Served by GitHub Pages at
[https://thinktrail.us](https://thinktrail.us).

## Structure

```
.
├── CNAME              # GitHub Pages custom-domain marker
├── index.html         # Landing page
├── privacy/
│   └── index.html     # Privacy Policy at /privacy
└── README.md
```

## Live URLs

- Landing: <https://thinktrail.us>
- Privacy Policy: <https://thinktrail.us/privacy>

## Updating

Edit the relevant HTML file and `git push`. GitHub Pages re-deploys
automatically in a minute or two.

When the Privacy Policy changes materially, bump the **Effective date** and
**Last updated** date in `privacy/index.html`.
