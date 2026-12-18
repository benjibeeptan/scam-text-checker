# Second Look: scam text checker

Paste a text or email you're unsure about. Second Look marks the parts that match common Australian scams (fake toll and parcel fees, "Hi Mum" new-number texts, changed bank details, crypto returns, remote-access apps, WhatsApp job offers) and tells you what to do next.

Live: https://benjibeeptan.github.io/scam-text-checker/

- Runs entirely in the browser. Nothing you paste is sent anywhere.
- 18 hand-written text rules plus link checks (shorteners, cheap domain endings, raw IPs, brand names on lookalike domains, fake .gov addresses).
- Knows about the 2026 SMS Sender ID Register "Unverified" label.
- Uses the Atkinson Hyperlegible typefaces for low-vision readers, since people 65+ account for 26.5% of Scamwatch losses.

Why: Australians reported $2.18 billion in scam losses in 2025 (ACCC / National Anti-Scam Centre, Targeting Scams 2025).

It can't prove a message is safe. Not affiliated with the ACCC, Scamwatch or any company named in the examples, which are all made up.

## Getting it to the people who need it

- **Android share:** add it to the home screen, then long-press any text, tap Share, and pick Second Look. It checks the message straight away (Web Share Target, see `manifest.webmanifest`).
- **Printable card:** [print.html](https://benjibeeptan.github.io/scam-text-checker/print.html) is a one-page A4 "5 signs" card with marked-up example texts and a QR code, for fridges and library noticeboards.
- **Noticeboard poster:** [poster.html](https://benjibeeptan.github.io/scam-text-checker/poster.html) is an A4 poster (prints well at A3) with tear-off URL tabs, plus a second page of four take-home cards for tech help sessions.
- **Easier to read:** three text sizes, big buttons, one-tap Paste, and a "Read this to me" button.
