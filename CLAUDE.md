# John's Lawn Care — CFAY

Single-file static site for John's lawn mowing service for base housing at
Fleet Activities Yokosuka (CFAY), Japan.

## Stack
- One `index.html` (HTML/CSS/vanilla JS inline). No build step, no framework.
- Hosted on GitHub Pages from `main` / root.
  Live URL: https://emmerjason-maker.github.io/johns-lawn-cfay/
- Custom domain planned later.

## Other pages
- `pushy-dos.html`: unlisted family scoreboard for Pushy Dos. Scores live in the
  Google Sheet, not here. Not linked from the lawn site. CONFIG at the bottom:
  `scriptUrl` (Apps Script web app) enables live reads, "Record a win", undo and
  avatar editing; the published CSV links are the read-only fallback.
  Multiple games: `CONFIG.games` lists the game tabs (first is the default);
  the sheet's Games tab column D holds the game (blank = Pushy Dos). Games added
  from the page (＋ Add game) are stored in the sheet's Game List tab (Game, Emoji);
  built-in game emojis are in `CONFIG.gameEmoji`.
  Trash talk: the sheet's Trash Talk tab (Time, Player, Message) is created
  automatically by the Apps Script's `say` action ({ player, text }, max 200 chars).
  The page shows the newest 40 messages and only shows the box when `scriptUrl` is
  live; localStorage `pd-me` remembers who's talking on each phone. To delete a
  message, delete its row in the Trash Talk tab. The box is chat-style: tap your
  name (avatar chips), then a message bar with ➤; quick replies fill the bar
  rather than sending. A "💬 N new" nudge under the summary uses localStorage
  `pd-talk-seen` (time of the newest message seen on that phone).
  @mentions: the @ button in the message bar inserts "@Name " (or @everyone);
  mentions show in that player's color, and a message calling out the person on
  this phone (pd-me) is highlighted and turns the nudge into "📣 X called you out!".
  Mentions are plain text in the sheet; no script change involved.
  Scored games (Golf): `CONFIG.scored` lists games kept on a hole-by-hole
  scorecard (lowest total wins). The Apps Script stores rounds in the sheet's
  Scorecards tab (Id, Started, Game, Status active/done/cancelled, Players, Holes,
  Scores as JSON, Finished) via `startCard`, `setScore`, `finishCard` and
  `cancelCard`. One active round per game. Finishing writes the lowest total to
  the Games tab as that game's win (a tie gives each tied player a win).
  "🏁 Finish early" works once every player has at least one hole in; only holes
  every player has a score for count. The "Start a round" player chips start
  unpicked (tap to add; picked ones show ✓ and the Start button shows the count).
  Pushy Dos winning hands: a collapsible "📜 Winning hands" card (static markup,
  section#rules) shown only on the Pushy Dos tab. Each rules card is a
  section.rules with data-game="<game>"; it shows only on that game's tab. Standard Pusoy Dos order:
  cards 3 low → 2 high, suits ♣ < ♠ < ♥ < ♦, five-card hands straight < flush <
  full house < four of a kind < straight flush. Edit there for house rules.
  Horse Racing (🏇): a win-based game (the 2–12 dice-and-cards horse race board
  game) with a "🏇 How to play" card (section#rulesHorse). Everyone holding the
  winning horse's cards gets one win per card: `CONFIG.multiWin` games open a
  "Who won?" dialog with a − / + counter (0–4) per player, sent as addWin
  { winners: [...] } (names repeat, max 4 each). All rows of one multi-win share
  the same Recorded time, and undo removes that whole group.
  Removing a player: tap their circle → 🗑️ Remove from scoreboard (Apps Script
  `removePlayer`). It clears only the Player/Avatar/Status cells in Standings (the
  Wins/Rank formulas stay; the empty slot is reused by the next added player).
  Their past games stay in the Games tab, so re-adding the same name restores
  their record. Blocked while they're in an active scorecard round.
- `pushy-dos-apps-script.gs`: the scoreboard's Apps Script logic. The Google
  Sheet's Apps Script project holds only `pushy-dos-apps-script-loader.gs`, which
  downloads and runs this file from GitHub Pages (cached ~10 minutes), so pushing
  changes here updates the live scoreboard with no paste or redeploy.
- `pushy-dos-script.html`: one-tap copy page for the loader (phone-friendly).
- `pushy-dos-avatars/`: illustrated player pictures (SVG). The sheet's Avatar
  column links to them by their GitHub Pages URL.
- `gamenight.webmanifest`, `gamenight-icon-*.png`: home screen app icon/manifest
  for the scoreboard (Japan theme; give the files new names when the icon changes, since iPhones cache it).
- Light/dark: the scoreboard follows the phone by default; the 🌓 Auto / ☀️ Light / 🌙 Dark button on the
  "Updated" line overrides it per device (localStorage `pd-theme`, applied via `data-theme` on <html>).
- `pushy-dos-favicon.svg`, `pushy-dos-favicon-{16,32,48}.png`: simplified browser-tab
  icon (gold trophy on a red sun with one sakura blossom).

## Where to edit
All content lives in the `CONFIG` object near the bottom of `index.html`:
business name, tagline, email, WhatsApp number (digits only, intl format),
Stripe Payment Link, service area, prices, equipment/shed note.
Change content there, not in the markup.

## Current content
- Standard mow — Mow, string trim fence line — $10
- Mow and bag — Clippings raked, bagged, and left in your trash area — $20
- John uses the customer's lawnmower and string trimmer, so he needs access
  to their outdoor shed.
- Contact: WhatsApp (primary) and email.
- Payments: Stripe Payment Link ("customers choose what to pay") with an
  auto-generated QR code; invoices sent from the Stripe dashboard.
  Plan is a separate Stripe account for this business.

## Still to do
- Fill in email and WhatsApp number in CONFIG (currently blank, which hides
  those buttons and shows a "coming soon" notice).
- Create the Stripe Payment Link and paste it into CONFIG.stripePaymentLink.
- Confirm home-based business approval for operating on base.

## Conventions
- Keep it a single self-contained file.
- Never commit Stripe secret keys. The public Payment Link URL is fine.
- When proposing changes, output the complete updated file for copy/paste.
- Design: lawn-stripe hero, Bowlby One + Figtree, greens with a mower-yellow
  pay button. Keep that look.
