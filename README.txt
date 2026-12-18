FRIENDLY BATTLE — build package

Files:
- index.html: game
- manifest.webmanifest + icon.svg: installable PWA metadata
- sw.js: basic offline shell cache

PLAY LOCALLY
Open index.html in a modern browser while connected to the internet (Three.js and PeerJS load from CDNs). For the most reliable phone experience, serve this folder from HTTPS or localhost.

INSTALL AS AN APP
Deploy the whole folder to an HTTPS static host (for example GitHub Pages, Netlify, or Cloudflare Pages). Open its URL in Chrome/Safari and use the browser's Add to Home Screen / Install option. A single local HTML file cannot install a service worker; HTTPS hosting is required for PWA installation and offline caching.

FRIENDLY ONLINE 1v1
Both players need internet access and must open the same deployed HTTPS URL. One player selects FRIENDLY ONLINE 1V1 and taps CREATE ROOM, then shares the room code. The other enters that code and taps JOIN ROOM. Once connected, start the match. This prototype uses PeerJS's public signaling service and direct peer-to-peer data; it is not a dedicated authoritative game server. The public signaling service and network/firewall conditions can affect connection reliability. For a production release, deploy a managed signaling/matchmaking backend and authoritative server.

NOTES
- The game is landscape-oriented but no longer blocks portrait mode; rotating to landscape gives the intended controls.
- The game uses stylized, low-poly 3D characters and fictionalized weapon models labelled M4A1, M1887, AWM, Desert Eagle and MP5.
- The minimap shows map cover only, not the opponent's live location.
