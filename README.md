# Mother Nance Website

Official website for the Mother Nance iOS app - a sourdough tracking companion.

## Pages

- **/** - Landing page
- **/privacy** - Privacy Policy
- **/terms** - Terms of Use
- **/support** - Support & FAQ

## Deployment

This site is deployed via GitHub Pages with a custom domain (mothernance.com).

### Setup Instructions

1. Push this repository to GitHub
2. Go to Settings → Pages
3. Set Source to "Deploy from a branch" (main branch, root folder)
4. Add custom domain: mothernance.com
5. Configure DNS at Porkbun (see below)

### Porkbun DNS Settings

Add these records:

| Type | Host | Value |
|------|------|-------|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | your-username.github.io |

## License

© 2025 Mother Nance. All rights reserved.
