# SOUNDWAVE MAIN APP - MASTER PLAN
Spotify base, we advance. Red/black. No Premium. No Audiobooks. No camera in Search.

## STACK
GitHub + Vercel (app) + Supabase (auth, database, admin bridge) + Cloudflare R2 (songs/covers/canvas)
Wave AI: Groq/OpenRouter, NOT Gemini. Test key first.
Payments: Flutterwave/Pesapal, Mobile Money + card.
Later: Expo phone app + C++ audio engine (Oboe/CoreAudio).

## WAVE AI DOMINATES
Floating orb every screen, talks first on open (voice+text, mutable).
Arranges home, builds queue/mixes, voice search, explains/translates lyrics, helps in Studio, announces approvals/saves/stats.

## HOME (red, long scroll)
Top 8 tiles, Jump back in, Your top mixes, Made for you, Trending Uganda, New releases,
Because you listened, Top artists, Charts, Fresh from Studio, Recently played, Wave picks.
New user: Top 50 Uganda + trending. Vinyl library icon. 12 languages.

## SEARCH
White bubble pops: "Ask Wave or search songs..." + mic.
Cards: Music, Studio, Live Events, Wave AI For You.
Discover tall cards #afrobeats #kadongo #gospel #amapiano. SoundWave Wrapped.

## LIBRARY
Chips: Playlists, Albums, Artists, My Songs. Liked Songs pinned (red gradient).
My Songs: user recorded/produced, Draft / Pending / Live + plays.
Publish -> Pending in dashboard -> approve = Live, reject+reason = Draft. Founder/board auto-live.

## NOW PLAYING
Canvas video loop background (artist uploads, admin approves, Data Saver pauses it).
Lyrics line + full karaoke + translate, seek, shuffle/repeat, queue, share, sleep timer, devices.
Wave button: explain song / make beat like this in Studio (same BPM/key).

## PROFILE
Tap pic: left drawer (View profile, Add account, Listening stats, Recents, Your Updates,
Settings and privacy, friends activity, Invite, Messages).
View profile: red header, followers/following, Edit, Playlists, Recently played artists.
Listening stats: minutes, rank among friends, top artist/song, share.
Settings long scroll: Data Saver, Private session, Account, Content, Privacy, Playback,
Notifications, Offline, Media quality, Wave AI voice/language, country/currency, Log out.

## PLAYLISTS
Create, upload cover or Wave generates cover, public/private.
Saves count, tap to SEE who saved it. Wave notifies owner. Privacy hide option.

## MONEY
Only income: Become an Artist fixed fee. Admin changes price at will in dashboard.
Live converter USD -> UGX/KES/etc by country. Pay -> reason -> admin approve -> artist opens.
Founder + board: free artist profiles first. Admin can grant free artist.

## ADMIN DASHBOARD (separate repo, same Supabase)
Charts/activity, board members add/revoke, artist approvals, track+canvas pending,
payments, artist fee settings, grant free artist.

## STUDIO
ChatGPT may design React/Web Audio version. No login/backend inside.
Publish plug: onPublish(projectJSON, wavFile). Code goes src/studio/, Vercel auto-deploys.
Everyone can create, only artists publish.

## BUILD ORDER
1 Foundation: this file, Supabase tables, app shell + Wave orb + mini-player
2 Player + Now Playing canvas
3 Library, My Songs, publish pending
4 Profile, stats, settings, messages
5 Playlists + savers
6 Payments + currency
7 Studio
8 Wave AI brain
## ADMIN DASHBOARD FULL
Only founder knows dashboard link. Board added inside by email, limited Board Panel in main app, cannot add members.
Charts: activity, revenue, users, top songs/artists/playlists, country/currency/language stats.
Artist applications (reason, approve/reject), pending songs + canvas (listen/watch, approve/reject+reason).
Artist fee change at will, grant free artist, ban users, remove songs/playlists, handle reports.
Broadcast notifications, Wave AI settings, Flutterwave settings.

## FLUTTERWAVE AUTOMATIC
Artist fee: Mobile Money + card. User pays -> Flutterwave webhook confirms automatically ->
payment recorded in Supabase -> dashboard notified -> admin approves reason -> artist profile opens automatically.
Failed/duplicate payments blocked automatically. Receipt sent. No manual checking screenshots.
Price in USD, live converter shows UGX/KES/etc by country.

## STUDIO BY CHATGPT
ChatGPT designs React/Web Audio studio with our rules. No login/backend inside.
Plug: onPublish(projectJSON, wavFile). We connect to My Songs + Pending + dashboard.
Everyone creates, only artists publish. Later C++ engine in phone app.

## AUTOMATIC, DILIGENT, SMART
Wave arranges home/mixes/queue per user. Approvals, payments, notifications, stats,
playlist save alerts, Wrapped, charts update themselves. Admin only decides, system does work.
## ADDITIONS
Home personalized by Wave per user/country/language/history. World web: every country own charts, top mixes, language, currency. Japan sees Japan, Uganda sees Uganda, all over world.

Instrumentals category: listen + Use in Studio. Only licensed/own music, no unlicensed uploads.

Studio by ChatGPT: 200+ inbuilt synth instruments, Wave generates beat, user edits, records vocals over instrumental, exports to My Songs, artist publishes to Pending then Live. Plug: onPublish(projectJSON, wavFile).

Flutterwave automatic: pay Mobile Money/card, webhook confirms, Supabase records, dashboard notified, admin approves, artist opens automatically. Fee changeable, grant free artist, USD + live currency converter.

Admin dashboard full: only founder knows link, board added inside by email with limited panel, charts activity/revenue/top songs/artists/country, artist + song/canvas approvals with reason, ban/remove/reports, broadcast notifications, Wave + Flutterwave settings.Profile pic upload/change by user, shown everywhere.
Wave generates unlimited dynamic home tiles beyond Top 8, personalized per user.

System automatic, diligent, smart: payments, stats, charts, mixes, notifications update themselves.
Playlist owner sees exactly who saved his playlist: list of usernames + profile pics + date saved, plus notification every new save. Only for public playlists.
## WAVE AI
Wave is SoundWave AI assistant inside app, chat + voice.
Organizes home scroll per user/country/taste, builds mixes and playlists on request,
recommends songs/artists, explains lyrics, helps artist write lyrics/titles/descriptions,
in Studio generates beats/instrumentals and helps mix song.
Wave learns from likes/skips/saves. Admin controls Wave settings in dashboard.
## 4 PILLARS
1. Wave AI: diligent unique manager of app in our absence, special design/personality.
2. Studio: create instrumental + record + publish.
3. Connection: main app, dashboard, studio connected as one system.
4. Money: Flutterwave system proper, secure, automatic, every coin recorded.
5. ## BETTER THAN SPOTIFY + INSTANT
Faster and more features than Spotify. Tap song plays instantly, pages load instantly.
Cloudflare CDN worldwide, preload next song, smart cache, lightweight app.
All systems automatic and well functioning.
Admin Price Control: fix/change artist fee, premium price, studio pro price, discounts/promos, free grants, currency rates. Changes apply instantly worldwide, price history saved.
