# The Badge

A short VGA-style story game about workload identity, on the same engine as [The Little Key](../thelittlekey/). Wren, a new Kubernetes workload (they/them), is issued a badge and learns what an SVID is as Ledger reads it to them. Later chapters cross the river to the old district, where workloads are handed keys directly and nobody asks who anyone is.

Working title and character name. Everything is fiction. The game is one HTML file. It contacts no real system.

## Play

Open `index.html` in a browser, or the landing page at `../thebadge.html`. Chapter One takes about 10 minutes. Nothing is stored between visits: a reload starts fresh.

## Chapter One: The Badge

Short lines, with things to do. Ledger asks whether you already know how signing works: **Yes, skip ahead** gives a two-line version, **No, show me** gives the full one. The skip path is 41 clicks end to end, the full path 47.

| Scene | What happens | Teaches |
|---|---|---|
| The hall | Kubernetes starts Wren on the shared floor; Point has already delivered the badge and private key | Workload, Workload API |
| The hall | **Hand Ledger your badge.** Ledger reads it line by line (badge panel under the picture): SPIFFE ID and URI SAN, trust domain | SPIFFE ID, URI SAN, trust domain |
| The hall | Ledger asks if you know signing. Full path: flashback to the SPIRE Server (signing request, CA key signs, Key Manager), seal checked with the trust bundle, **Sign the slip** (CertificateVerify), a question on which key checks it, no replay, **Check Ledger's badge and signature** (mutual TLS, one-time session key) | The seal, proof of possession, two private keys, mutual TLS |
| The hall | Fine print, receipt accepted, two questions | One URI SAN, leaf |
| The lobby | Three badges against the trust bundle board | Trust bundle, separate trust domains |
| The hall | Another replica: **Hold the two badges side by side**, one question on a stolen replica key | Instances share a SPIFFE ID, not an SVID |
| The hall | The badge fades; Point swaps badge and key | Rotation; attestation teased |
| The window | **Look out the window**: the old district, shared keys, a building goes dark | Sets up Chapter Two |

## Beat types

`n` narrator, `w` Wren, `o` another character, `ask` a question (wrong answers explain why), `do` an action button the player must press, `choose` a branch (each option jumps to a beat `id`), `goto` an invisible jump (ends the full signing path at `fine`).

## Chapter Two: The Old District

| Scene | What happens | Teaches |
|---|---|---|
| The hall | Ledger: receipts must also be filed at the old archive across the river | |
| The bridge | **Send a receipt to the archive**: Wren's request crosses (Wren stays a workload on Node 7) | Calls cross boundaries, workloads don't |
| The archive | The clerk only asks for the key. The Archive Key explains its plight: one key for everything, eleven years old, copies everywhere | Long-lived shared credentials |
| Flashback | Five years ago, a contractor pinned the code (with the key) to the public board. From the news: Toyota T-Connect | Public exposure; why a never-expiring key stays dangerous |
| The archive | Where the clerk keeps the key: file, password, environment variable, vault, token, file | The bottom turtle (secret zero) |
| The archive | The last key change darkened three buildings | Why rotating a shared key hurts |
| GitGuardian | **Open GitGuardian**: incident #3107, PostgreSQL Credentials, four occurrences (two repos, Slack, public GitHub), valid, remediation workflow | Finding every copy and consumer before rotating |
| The lobby | Wren stops at STAFF ONLY: how are badges made? | Sets up Chapter Three |

The GitGuardian window reuses The Little Key's styles (copied from LossyInc). It reopens from the GitGuardian button once seen.

## Chapter plan

See the project doc games/THEBADGE-PLAN.md: nine chapters through the SPIFFE book, each told to Wren by a character with a plight, with real incidents as flashbacks.

## Point

Short for Workload Endpoint, the place the Workload API is served from. Drawn as a small round flying robot with translucent wings, a star antenna and a satchel of badges. He is the node agent's messenger, always in a hurry. He has already delivered Wren's badge and private key before Wren finishes booting, swaps both at rotation, and flies in and out of the STAFF ONLY door where the agent works. `drawPoint()` in index.html.

## Two private keys

The game keeps them apart, as SPIRE does: Wren's own private key is delivered with the badge and used in mutual TLS; the authority's signing key stays with the SPIRE Server (Key Manager, ideally a KMS, or an upstream authority) and only signs badges. SPIRE's concepts page says the agent sends workload CSRs to the server, which signs them, so the game has the agent make Wren's key pair and request.

## Phone or desktop

The game checks two things, live, so rotating a phone or resizing a window just works:

- **Can it hover?** (`hover: none` means a touch screen.) On touch, everything you can look at gets a dotted yellow outline (Wren gets a teal one), there's no hover label, and every instruction says tap instead of click. With a mouse, names appear at the top when you point at things, and the keyboard keys are listed.
- **How much room is there?** Under 700px wide (a phone held upright): the Next button is a full-width bar that stays at the bottom of the screen, the other buttons get short labels (Back, Badge, Codex, Save, Help, Restart), the badge panel shows only the line being read, questions stack full-width, and dialogs fill the screen. A phone held sideways (under 520px tall): the picture sits on the left and the badge, story text and buttons on the right. Desktops and tablets: the picture shrinks to fit the window height, so the story text and Next always stay on screen.

The How to play window has a version for each, built in `fillHowto()`.

## Save codes

`TB-XXXX-XXXX`, 32 bits in hex: story beat (bits 0 to 7), codex entries in `CODEX` order (bits 8 to 26), checksum (bits 27 to 31, same scheme as The Little Key). Questions before the saved beat count as answered.

## Sources for every fact

- SPIFFE concepts: https://spiffe.io/docs/latest/spiffe-about/spiffe-concepts/
- X.509-SVID standard: https://github.com/spiffe/spiffe/blob/main/standards/X509-SVID.md
- SPIFFE ID standard: https://github.com/spiffe/spiffe/blob/main/standards/SPIFFE-ID.md
- Trust domain and bundle standard: https://github.com/spiffe/spiffe/blob/main/standards/SPIFFE_Trust_Domain_and_Bundle.md
- Workload API standard: https://github.com/spiffe/spiffe/blob/main/standards/SPIFFE_Workload_API.md

The badge times (09:00 to 10:00) are an example, not a SPIRE default.

## Look

320×200 canvas scenes drawn in code and quantized to a 256-colour VGA palette with ordered dithering (renderer copied from The Little Key). Dialogue in Comic Sans (Comic Neue fallback), status and buttons in VT323. Nothing blinks or moves on its own. Faces are plain: dot eyes, small mouths.
