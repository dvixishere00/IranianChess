IranianChess GitHub Pages PWA

1) Create a GitHub repository.
2) Upload ALL files in this folder to the repository root.
3) GitHub repository -> Settings -> Pages -> Deploy from a branch -> main -> /(root) -> Save.
4) Wait for GitHub Pages URL to become available.
5) On Android Chrome open the URL -> menu -> Add to Home screen / Install app.
6) Launch from the home screen. Manifest requests fullscreen display, but Android/browser may still show system UI depending on device policy.

IMPORTANT BACKEND REQUIREMENT:
This project is the original IranianChess game page with PWA metadata. The game currently sends API requests to relative paths such as api/state.
GitHub Pages is HTTPS, while your VPS address is currently HTTP. Browsers block HTTPS pages from calling HTTP APIs (mixed content), and cross-origin requests also need CORS.
Before online accounts/multiplayer can work from GitHub Pages, put the Python server behind an HTTPS domain/reverse proxy and configure config.js:
window.CHESS_API_BASE = 'https://YOUR-HTTPS-API-HOST';
The backend/proxy must permit the GitHub Pages origin via CORS, or proxy /api/ on the same GitHub Pages origin. Do not put Account.txt, State.json, Bans.json, or server.py in the public GitHub repository.
