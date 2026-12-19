# Last Call — 2–4 Player Online Party Game

**Version 1.1.0**

A drinking/party card game for 2–4 adults playing together over the internet
on their phones. No signup, no app install, no server to run: one person
hosts from their phone, everyone else joins with a 5-letter room code.

The whole game is the single file **`index.html`**. Put it on GitHub Pages
once, then share the link forever.

## Put it on GitHub Pages (one time, ~5 minutes)

1. Go to [github.com](https://github.com) and sign in (create a free account
   if you don't have one).
2. Click **+ → New repository**. Name it something like `last-call-game`.
   Set it to **Public**, then **Create repository**.
3. On the repo page, click **uploading an existing file** (or
   **Add file → Upload files**) and upload **`index.html`** from this folder.
   Click **Commit changes**.
4. Go to **Settings → Pages** (left sidebar).
5. Under **Build and deployment → Source**, choose **Deploy from a branch**.
   Set Branch to **`main`** and folder to **`/ (root)`**, then **Save**.
6. Wait a minute or two. Your game will be live at:

   `https://YOUR-USERNAME.github.io/last-call-game/`

   (GitHub shows the exact address at the top of Settings → Pages.)

That's it. To update the game later, upload a new `index.html` over the old
one in the repo and GitHub Pages redeploys automatically. The game also
**checks for its own update on load**: when a newer version is live on your
GitHub Pages site, players see a "tap to update" banner (their room code is
kept), so nobody gets stuck on a stale cached copy. The version number is
shown at the bottom of the page, and if a guest joins on a different version
than the host, they get a heads-up.

## How to play

**Host:** Open the game link on your iPhone, enter your name, tap
**🍸 Host a game**. You'll get a room code (e.g. `K7QX2`). Tap
**Share join link** and text it to your friends — the link already contains
the code (`?room=K7QX2`), so they just enter their name and tap **Join game**.
Or read them the code and they can type it in.

**Guests:** Open the link (or the game page + type the code), enter your
name, tap **Join game**. 2–4 players total, host included.

**Lobby:** Everyone sees who's in. The host sets two toggles before starting:

- **🔞 Adults Only / Erotic deck** (default **OFF**) — mixes frank erotic
  prompts into the deck. 18+ only; everyone playing should be a consenting
  adult. All players can see whether it's on.
- **🖼️ Custom image cards** (default **ON**) — shuffles everyone's custom
  image cards into the deck (see below).

Host taps **Start game** when at least 2 players are in.

## Rules

Turns rotate; a round is everyone having a turn. Sip counters are kept for
every player. The deck (88 built-in cards, +35 more with the Adults Only
deck on, + any custom cards) is shuffled and dealt without repeats until it
runs out, then reshuffled.

- **Truth or Drink** — the player whose turn it is answers honestly, or
  drinks (+1 sip). Passing also costs +1 sip. The sip is always an option
  instead of answering.
- **Never Have I Ever** — everyone votes *I have* / *Never*. Everyone who
  has done it drinks (+1 sip). Votes stay hidden until everyone has voted.
- **Most Likely To** — everyone votes for a player. The most-voted drinks
  (+1 sip); ties all drink.
- **Would You Rather** — everyone votes A or B. The minority drinks
  (+1 sip). A perfect tie: everybody drinks. Unanimous: nobody drinks.

After each card the results are revealed to everyone, and the host taps
**Next card**. The host can end the game back to the lobby at any time
(sips reset on the next start).

## Customize cards with your own images 🖼️

Tap **Customize cards with my images** on the home screen (or **My custom
cards** in the lobby):

1. Choose a card type: Truth or Drink, Never Have I Ever, Most Likely To,
   Would You Rather (with your own A/B options), or 🔞 Adults Only.
2. Optionally write a caption/prompt — or leave it blank for an image-only
   card.
3. Pick one or more images from your phone's photo library. Each image
   becomes a card with that type and caption.

Good to know:

- **Your images never leave your phone** except to the other players in a
  game you're in. They are shrunk (max ~800px JPEG) and stored in your
  browser's local storage on that phone, so they're still there next time
  you open the game on the same phone/browser. Nothing is uploaded to
  GitHub or any server — the GitHub page is just the game code.
- When a game starts with **Custom image cards** on, the host's custom
  cards **and each guest's custom cards** (up to 12 per guest) are shuffled
  into the deck and shown to everyone when dealt. So only add images you're
  happy for the room to see.
- 🔞 Adults Only custom cards only enter the deck when the Adults Only
  deck toggle is also on.
- Limit is 24 custom cards per phone, and browser storage is finite — if
  you hit "storage is full," delete a few cards in the Customize screen.
- Remove cards any time: **Delete** on a card, or **Delete all my custom
  cards**. Clearing your browser's site data also removes them.
- Custom cards are per-phone and per-browser: cards added on your iPhone
  won't appear on your laptop, and vice versa.

## How the multiplayer works (and its limits)

The game uses [PeerJS](https://peerjs.com) WebRTC data channels. PeerJS's
free public broker is used **only to introduce the phones to each other**;
after that, game traffic (votes, sips, custom card images) flows
peer-to-peer between the players' phones. There's no game server, no
account, and nothing to pay for.

Honest limitations:

- **The host's tab must stay open** for the whole game. If the host closes
  the tab or their phone dies, the game ends. Guests who disconnect can
  rejoin with the same code while the host is still hosting. The game asks
  the host's phone to keep its screen awake while hosting, where the
  browser allows it.
- Very restrictive networks (some corporate/hotel Wi-Fi) can block
  peer-to-peer connections. If a guest can't join, try switching between
  Wi-Fi and mobile data.
- Room codes are first-come: if a code is somehow already in use, the host
  just taps Host again for a fresh one.

## Troubleshooting

- **"Room not found"** — check the code letter by letter, and make sure the
  host still has the game open on the lobby/game screen (not closed or
  backgrounded for a long time — iOS may suspend the tab; host should keep
  the game in front).
- **"Room is full"** — 4 players max. Someone has to leave first.
- **Guest joined but sees an old screen** — have them leave and rejoin with
  the same code.
- **Custom card image looks soft** — images are compressed to ~800px so
  they sync quickly and fit phone storage. That's deliberate.
- **Page shows an old version after you updated it** — GitHub Pages can
  take a minute to redeploy; the game checks for updates on load and shows
  a tap-to-update banner when a newer version is live. The version at the
  bottom of the page tells you which copy you're on.

Drink responsibly. Passing always costs a sip instead of answering — that's
the whole point of the sip.
