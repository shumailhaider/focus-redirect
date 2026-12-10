# Focus Redirect

**Don't block. Redirect.**

A focus app for anyone who opens Instagram, TikTok or Snapchat on autopilot. Normal app blockers don't work well, because blocking one app just moves the habit to another. Focus Redirect takes a different approach: when you reach for a blocked app, it shows you something *you* chose to do instead, like a snooker drill, a cardistry move or a deep house playlist, plus the commitment you wrote when you were thinking clearly.

> 🚧 **Work in progress.** The frontend (Phase 1) is complete. The backend is being built next. See the [roadmap](#roadmap).

![Focus Redirect screenshot](screenshot.png)

## Features (Phase 1)

- **Commitment contract.** Write your commitment in your own words and set a goal. Once saved, it locks. To change it, you have to type a full sentence starting with *"I am giving up because…"* and give a real reason. The friction is deliberate: quitting should take effort.
- **Blocked apps manager.** Tap to toggle which apps get intercepted (Instagram, TikTok, Snapchat, Facebook).
- **Redirect list.** Add and remove your own alternatives to scrolling.
- **Intercept preview.** Simulates the screen you'll see when a blocked app is caught: your commitment quote, your redirect options, and counters for how many times you were intercepted vs. redirected.
- **Saves automatically** with `localStorage`, so data survives closing the browser.
- **Custom dark UI** with a mobile-style bottom navigation bar, designed from scratch.

## Built with

HTML5 · CSS3 · Vanilla JavaScript · localStorage · Tabler Icons · Google Fonts

## Design decisions

| Decision | Why |
|---|---|
| Redirect instead of block | The habit is the scrolling, not any one app |
| Typed sentence to unlock | A dismiss button takes no thought. Writing your reason does. |
| localStorage first | Test the user flow before building server infrastructure |
| Three separate screens | Each screen has one job, which makes it easier to extend later |

## Roadmap

- [x] **Phase 1:** Frontend: contract, blocklist, redirects, intercept preview
- [ ] **Phase 2:** Backend: REST API and database to log every interception, replacing localStorage with `fetch()` calls; deploy online
- [ ] **Phase 3:** Android app that detects when a blocked app opens and shows the redirect screen instead
- [ ] **Phase 4:** Time-aware friction (stricter during your "danger hours"), weekly honest report, laptop blocker

## Run it

No installation needed. Download the repo and open `index.html` in your browser.
