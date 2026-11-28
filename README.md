# 🎓 CampusOne — Student Portal

> A responsive, unofficial academic portal demonstration inspired by Dayananda Sagar University. Not affiliated with or operated by DSU.

[Live demo](https://tejas-c-0.github.io/Login-page/) · [University website](https://www.dsu.edu.in/)

## Overview
CampusOne demonstrates a modern student/faculty sign-in experience and illustrative academic dashboard using vanilla web technologies.

## Features
- Responsive two-panel interface and campus visual
- Student and faculty demo roles
- Password visibility, validation and one-click demo fill
- Persistent theme and optional remembered demo ID
- Sample attendance, CGPA, courses and notices
- Keyboard focus indicators and accessible form labels

## Demo access
| Role | Demo ID | Password |
|---|---|---|
| Student | STUDENT001 | Demo@123 |
| Faculty | FACULTY001 | Demo@123 |

**Never enter real credentials.** Authentication is simulated in JavaScript; no backend, database, real student records or password transmission. Only the sample ID and theme can be stored locally.

## Technology
HTML5, CSS3, vanilla JavaScript, localStorage.

## Run locally
Clone this repository and open index.html, or serve it with `python -m http.server 8000`.

## Deployment
GitHub Settings → Pages → Deploy from a branch → main → / (root). A live URL requires successful deployment.

## Architecture
`index.html` contains markup, responsive styles and the demo state machine. Login validation → sample dashboard → sign out.

## Roadmap
- Separate UI modules and automated accessibility tests
- Additional sample academic views
- Secure backend only for a future authorized implementation

## Credits
Developed as an independent student project by Tejas-c-0. University branding and third-party imagery remain with their respective owners. External campus imagery requires internet access and verification before submission.
