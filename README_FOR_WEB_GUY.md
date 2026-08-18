# Clint, LaNae, Sabo & Billy Golf App — Website Handoff

## What this is
A mobile-first static web app for Clint, LaNae, Sabo & Billy. Bear Lake West is preloaded as the default course.

No build step is required. The app is plain HTML/CSS/JavaScript.

## Files to upload
Upload these files together in the same public web directory:
- `index.html`
- `manifest.json`

Example deployment path:
- `https://yourdomain.com/golf/`

The web server should serve `index.html` as the default document.

## Hosting requirements
1. HTTPS is strongly recommended/expected for normal mobile use.
2. Public internet access is required for live shared rounds.
3. The browser must be allowed to connect to the PeerJS CDN/signaling service.
4. Do not block outbound WebRTC/WebSocket traffic.
5. The site currently references an Unsplash image remotely for the course hero image.

## External dependency
The app loads PeerJS from:
`https://unpkg.com/peerjs@1.5.5/dist/peerjs.min.js`

This is what allows the current Host/Join live round feature to work without a custom backend.

## Current app features
- Default course: Bear Lake West
- Players: Clint, LaNae, Sabo, Billy
- Editable handicaps
- Create/edit round
- Hole-by-hole score entry
- Host/Join live round using a 4-digit room code
- Player-specific score entry for joined players
- Host can edit every player's score
- Live leaderboard
- Gross skins with carryovers and configurable skin value
- Stroke Play / Skins / Nassau / Stableford selection
- Money pot and settlement screen
- Saved round history
- Local/offline scoring mode
- Mobile-friendly interface
- Web-app manifest for add-to-home-screen behavior

## How live multiplayer works now
1. One player opens the site and selects Host New Shared Round.
2. The app creates a 4-digit room code.
3. The other players open the same website, select their player name, enter the room code, and join.
4. Each joined player can enter only his/her score.
5. The host is the master copy and can edit all scores.
6. Score changes are synchronized peer-to-peer while connected.

## Important current limitation
There is NOT yet a permanent cloud database.

- The host browser is the master copy during a shared round.
- The host should keep the app/browser open during the round.
- Saved history and balances are stored in `localStorage` on each device/browser.
- If browser data is cleared, that device's locally stored history is lost.
- A live room is not a permanent server-side record.

This version is good for testing and real use with the same four players, but the next production upgrade should use a real backend such as Supabase or Firebase.

## Recommended production upgrade
For a more permanent version, replace peer-to-peer master-state storage with a cloud backend providing:
- User/player accounts
- Permanent shared rounds
- Reconnection after closing the app
- Cross-device round history
- Server-side score storage
- Trip/season standings
- Push notifications
- Secure access controls
- Automatic backups

## Deployment test checklist
After upload, test all of the following on two separate phones using cellular or Wi-Fi:
- Site opens without console errors
- Bear Lake West appears on Home
- Host creates a 4-digit room code
- Second phone joins using a different player name
- Both phones show connected/online status
- Joined player changes a score
- Host receives the score change
- Leaderboard updates on both devices
- Skin totals update after completed holes
- Host can update the pot/settlement
- Joined player cannot edit another player's score
- Finished round appears in History
- Refreshing a phone preserves its local saved state

## Branding / title
Current browser/app title:
`Clint, LaNae, Sabo & Billy Golf`

Current short app name:
`Golf Crew`

## Easy items to customize in index.html
Search for these values:
- `Bear Lake West`
- `Clint`
- `LaNae`
- `Sabo`
- `Billy`
- `skinValue`
- `--green`

## Optional cleanup before public launch
- Replace the remote Unsplash hero photo with a licensed/local Bear Lake West image.
- Add proper 192x192 and 512x512 app icons to `manifest.json`.
- Add favicon/apple-touch-icon files.
- Add privacy/error/help pages if sharing beyond the four-person group.
- Consider a custom domain such as `golf.<yourdomain>.com`.

## No special server language required
PHP, Node, Python, WordPress, and a database are NOT required for this current version. It can be hosted as static files on most standard web hosting platforms.
