# DentisQB iOS

Thin native iPhone wrapper (SwiftUI + WKWebView) around the live DentisQB site:
https://dentisqb-glass.asu-dqb.workers.dev

Data stays live because the app loads the production site. The IPA is built
unsigned on GitHub Actions (macOS) and distributed through AppDrop, where each
installer signs it with their own Apple ID.
