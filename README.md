# Bolo Deutsch — free iPhone PWA

No paid API, backend, credentials, Apple Developer account or Mac.

## Free hosting on GitHub Pages
1. Sign in to GitHub in a browser; create a public repository (only generic app code, no private data).
2. Extract this ZIP and upload all the files directly to the root of the repository, including index.html, manifest, sw.js and icons.
3. In repository Settings → Pages, choose Deploy from a branch, main, /(root), and Save. When GitHub displays the published URL, open it in Safari.
4. On iPhone tap Share → Add to Home Screen. Enable Open as Web App if shown.

## How it works
Use the microphone for Bengali if speech recognition is supported by the iPhone/browser; otherwise type in Bengali. The app uses the free MyMemory translation API (5,000 anonymous characters/day per service quota; 500 UTF-8 bytes/request) and Tatoeba example search. Examples are machine-translated to Bengali and may be incomplete or inaccurate. Up to three matching sentences are shown; not guaranteed for arbitrary words or phrases. For bundled lessons, grammar, Bengali pronunciation approximation and three original examples are available offline. German audio uses device speech synthesis. No automatic register conversion for online translations. Vocabulary is saved locally.

Text is sent to external services and audio may be processed by the browser's speech provider. Never send confidential content. External services may change availability, quotas or browser-access policies; no paid fallback is enabled. This build was syntax checked but live endpoint access and iPhone behavior could not be tested in this environment.