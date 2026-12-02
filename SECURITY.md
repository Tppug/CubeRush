# Security Policy

## Supported Versions

Cube Rush 3D is currently maintained as a standalone web application. Security updates and fixes apply to the latest version in the repository:

| Version | Supported          |
| ------- | ------------------ |
| Latest  | :white_check_mark: |

## Reporting a Vulnerability

Because this project runs client-side in the browser (using HTML5, CSS3, JavaScript, Three.js, and browser storage/APIs), there is no central backend server operated by the project maintainers. However, if you discover a security issue or a potential vulnerability—such as an unsafe external resource load, cross-site scripting (XSS) risk in custom/embedded content, or data exposure—please report it responsibly:

1. **Do not** open a public issue with exploit details before a fix or mitigation is available.
2. Contact the project maintainer privately via the contact method listed on the repository or profile.
3. Include a clear description of the issue, steps to reproduce it, and any relevant browser or environment details.

You can expect an acknowledgment as soon as possible, along with updates as the issue is investigated and addressed.

## Security Notes for Deployers & Players

* **Third-Party Resources:** The game loads external assets (such as Three.js from a CDN and Google Fonts) and optionally reads local files/storage in the browser. If hosting it yourself, review your Content Security Policy (CSP) and ensure hosted files come from trusted sources.
* **Local Storage:** High scores, settings, and game progress are stored locally in the browser rather than on a remote server. Avoid playing on shared or untrusted devices if you do not want local game data persisted.
