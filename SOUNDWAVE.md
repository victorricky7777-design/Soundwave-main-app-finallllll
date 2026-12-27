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
