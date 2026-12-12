# TAIM Agri-Chain OS: version history

## v1 (2 Dec 2026): first saved version
Earlier edits were not saved separately, so v1 is the app as it stands now.
- Five-plus tabs: Farm & Agronomy, 4-Vertical Supply Chain, QR Traceability, TAIM Academy, Public Ledger, Company & Work Log
- Crypto-style public ledger: SHA-256 hash chain, charts, verify button, tamper demo
- Company profile and work log (who, section, activity, date and time)
- Weather card (live Open-Meteo forecast, searchable location or current location)
- Themes: Auto, Light green, White, Dark
- TAIM logo in the header; "Invented by Matome Masipa" in the footer
- Backend: PostgreSQL schema (multi-company), FastAPI service, Docker file

## v2 (3 Dec 2026): passport NFT per batch
- Each batch gets a passport token status: Pending, Minting, Minted, Failed or Blocked (THC above 0.200%)
- "Mint passport token" button on every batch passport; Token column in the batch list
- Demo page simulates minting (labelled as simulated); connected version mints on Hedera
- Backend: passport_tokens table, POST /api/batches/{code}/mint (admin key required), Node minter (create-token.js, mint.js)
- Transaction ID saved to the ledger block's anchor_tx; HashScan link shown in the passport
- Footer shows "Version 2"
- Not yet tested on the live Hedera test network

## v3 (3 Dec 2026): login and company sign-up
- Company sign-up (creates the company and its owner) and log-in screen in the connected version
- Passwords stored with scrypt; sessions in a secure HttpOnly cookie; login attempts limited (5 failures, 15 minute lock)
- Roles: owner (company settings, team, minting) and team member (work log, harvests)
- The server takes the company from the logged-in user, so one company cannot see another's data
- Work log names now come from the logged-in user and cannot be typed in by someone else
- Owner can add team members, deactivate them, and everyone can change their own password
- "Add a section" form so a new company can set up its own fields, camps or pens
- All user-entered text is now escaped on screen (blocks script injection); origin check and security headers on the API
- Minting now needs the owner's login instead of an admin key
- Demo page is unchanged for visitors: it has no server, so there is no login there
- Footer shows "Version 3". Tested with a simulated server; not yet tested against a real PostgreSQL database

### v3 update (3 Dec 2026): header and phone mode (kept as v3, files replaced)
- Header shows "Agri-Chain OS v3" with "Invented by Matome Masipa" under the name; "Prototype" text removed
- On a phone without a server, harvests you add are now remembered in the browser (stay after reload)
- "Clear data saved on this phone" button in the Company & Work Log tab

## v4 (3 Dec 2026): Algorand NFTs and team chat
- Passport tokens can now be minted on Algorand as well as Hedera; each batch shows a status and a mint button per network
- Algorand passports are one-of-one assets (ARC-69 note holding the batch code and ledger hash); each needs 0.1 ALGO of minimum balance
- Server setting CHAINS chooses which networks are switched on; migrations/v4.sql upgrades an existing v3 database
- Team Chat tab: whole-company channel and one-to-one messages, unread badges, polling every 5 seconds (server version); a local practice chat in the demo
- "Pick from phone contacts" in the team panel (Chrome on Android) fills in a new team member; optional WhatsApp message to tell them
- Messages are stored on the company's server and are not end-to-end encrypted
- Header and footer show v4. Tested in a browser with a simulated server; Algorand minting, Hedera minting and real chat not yet tested on live networks or a real database

## v5 (3 Dec 2026): logo above the name, M. Masipa registered
- Header: TAIM logo on top, "Agri-Chain OS v5" underneath, left-aligned (also on a phone)
- M. Masipa (CEO & CTO) now appears by default: shown in the header, prefilled as the person recording work and harvests, in the work log, and in the chat list
- Connected version: job titles for every user (sign-up and add-team-member forms, team table, sign-in header); migrations/v5.sql adds the column
- seed_founder.py: one-time script that creates the TAIM company and registers M. Masipa (CEO & CTO) as owner; you choose your own password when you run it
- Header and footer show v5. Tested in a browser with a simulated server; not yet tested against a real database

## v6 (4 Dec 2026): ready to host online from a phone
- Backend bundle is now one flat folder (no sub-folders), so it can be uploaded to GitHub from a phone
- Dockerfile and render.yaml: one-step setup on Render.com with a managed PostgreSQL database
- The database tables are created automatically on first start
- ALLOW_SIGNUP setting: switch it to 0 after your own account exists so strangers cannot create companies; the sign-up link then disappears from the login screen
- /healthz check for the hosting service; real client IPs used for login lockout behind the host's proxy
- Migration files renamed migration_v4.sql and migration_v5.sql
- Hosting guide written as a doc (see the doc "Putting TAIM Agri-Chain OS online from your Samsung")
- Header and footer show v6. Deployment steps not yet tested on a live host

## v7 (4 Dec 2026): CEO and CTO titles removed
- "CEO & CTO" removed from the header line, the footer and the sign-up example text
- M. Masipa is still registered by default (name only); "Invented by Matome Masipa" stays under the app name and in the footer
- seed_founder.py now registers M. Masipa as owner with no job title
- Header and footer show v7

## v8 (4 Dec 2026): one name at the top
- Demo/phone mode: the extra "M. Masipa" line under the company line is removed; only "Invented by Matome Masipa" remains at the top
- Connected version still shows the logged-in person's name so team members can see who is signed in
- Header and footer show v8

## v9 (4 Dec 2026): no name in the top area
- "Invented by Matome Masipa" removed from the header; the credit stays in the footer
- Connected version: the signed-in person's name moved out of the header into the "My account" card on the Company & Work Log tab
- Header and footer show v9

## v10 (4 Dec 2026): share, five networks, heat-zone map
- Share buttons (weather card and every batch passport) open the phone's own share menu (WhatsApp, Facebook, Instagram and others); falls back to copying the text. The message includes the current weather and any weather events (rain or thunder days) plus batch facts, and no worker names
- Top line now reads "<company> · <type> · Invented by M. Masipa"
- Passport NFTs can be minted on five networks: Hedera, Algorand, XRP Ledger, Stellar and TRON. A network switches on by itself when its keys are set. New minters: mint-xrpl.js, mint-stellar.js, mint-tron.js; TRON needs the TaimPassport.sol contract deployed first (untested, unaudited)
- Tapping the hectares card opens a to-scale map of the sections: heat colours by harvest yield per hectare or by THC level, orange dashed outline for harvest-ready sections, green outline for harvests in the last 14 days, Open in Maps links
- Sections can store latitude and longitude (Add a section has a "Use my current location" button); migration_v10.sql upgrades an existing database
- Version label v10. Tested in a browser with a simulated server; none of the new network minters have been run against a live network

## v11 (4 Dec 2026): outdoor hemp courses in TAIM Academy
- Three courses, nine lessons: Start Right (rules, site and soil, seed and planting), Grow and Protect (feeding and water, weeds/pests/disease, growth stages), Harvest to Product (THC test and timing, harvest/retting/baling, field to four products)
- Every lesson has an original drawing (flow charts, soil profile, row spacing, water-need chart, W scouting path, growth stages, stalk cross-section), key points and a "do this on your farm" task linked to the app
- Lesson progress is saved on the device; course cards show progress
- Figures scroll sideways on small phones so the writing stays readable
- General training material only; permits, seed rates and dates must be confirmed with the regulator and a local agronomist
- Version label v11. Backend unchanged from v10

## v12 (4 Dec 2026): watch-only wallet and real QR codes
- New Wallet tab: assets ZAR (rand cash typed in by you), ZARU, Bitcoin, Hedera (HBAR) and Algorand (ALGO), with the total in rand
- Watch-only and non-custodial: you add public addresses; balances come from public networks (Hedera mirror node, Algorand algonode, Blockstream, Solana RPC) and prices from CoinGecko; no private key or seed phrase ever enters the app
- ZARU is read from a Solana address plus the token address you copy from the official source (reports say ZARU runs on Solana; it is valued at R1 each)
- NFT gallery: TAIM passport NFTs from the app plus NFTs found at your Hedera and Algorand addresses
- Receive window with a scannable QR code, copy and share, with a network warning for each asset
- Real QR encoder (Kazuhiko Arase, MIT licence) bundled; batch passports now show a real scannable QR (it used to be a decorative pattern) holding the batch code and the first 32 characters of the ledger hash
- Real Networks / Test Networks switch for the wallet
- Server security settings now allow the wallet's public data sources
- Demo page cannot reach those networks, so it shows clearly labelled sample figures
- Version label v12. Tested in a browser with mocked networks; not tested against the live networks

## v13 (8 Dec 2026): send NFTs, hybrid data design, live weather
- Send NFT: owner can send a minted passport to a buyer on any of the five networks, from the batch passport or the wallet NFT gallery; address check, confirmation tick, "Sent" or "Offer sent" status, work-log entry. Server: POST /api/batches/{code}/send/{chain} (owner only) with send-hedera.js, send-algorand.js, send-xrpl.js, send-stellar.js, send-tron.js. XRP passports are now minted transferable (offer the buyer must accept); the TRON contract gained an issuer-only adminTransfer (redeploy needed). migration_v13.sql upgrades an existing database
- Hybrid data design (option C): "Where your data lives" card on the Public Ledger tab; private data stays in the database, only fingerprints and token ids go on blockchains
- Weather: live Open-Meteo forecast for searched places or the browser's location; no stale demo weather is displayed as if live
- Version label v13. Browser-tested with a simulated server; send scripts not run on live networks

## v14 (12 Dec 2026): weather accuracy
- Replaced the dated weather snapshots with live Open-Meteo forecast data in both `index.html` and `taim-agri-chain-os_v13.html`
- Weather can be searched by place or requested for the device's current location; a refresh action reloads the selected forecast
- Displays current conditions, apparent temperature, humidity, precipitation, wind, and a three-day forecast; API failures now show an error instead of presenting stale conditions as current
- JavaScript syntax checked. Still verify live weather requests and location permissions from the published site; live API access was unavailable in the development environment
