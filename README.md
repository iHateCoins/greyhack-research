# Greyline research publishing site

This repository publishes the isolated Greyline SLM lab. Development remains in [Hacking-Sim / research/llm](https://github.com/iHateCoins/Hacking-Sim/tree/research/llm). The publishing workflow builds a pinned upstream research commit; changing that pin deliberately controls what is released. The game repository's Pages configuration is untouched.

## Enable the site (one-time owner setup)

1. Open Settings → Pages in this repository.
2. Under Build and deployment, set Source to GitHub Actions.
3. Open Actions → Publish SLM lab → Run workflow on main. If an earlier deployment failed before Pages was enabled, run again.
4. Open the deployment URL reported by the successful deploy job. Expected URL: https://ihatecoins.github.io/greyhack-research/

## Device test

On Safari or a desktop browser, open the lab, install the offline pack, wait for installation, then close/reopen and check offline readiness. Start with CPU/WASM, select a preset and generate a response. Then enable airplane mode, close/reopen and repeat. Export results for analysis. Do not import actual saves or personal information into this synthetic test lab.

Model and runtime assets are fetched during the build, verified and included in the Pages artifact. No external inference service or required external asset host during normal installed use. The initial online install needs this site. Local storage can be evicted. Real inference, iOS performance and redistribution notice review remain research gates. The lab is hosted at a separate repository path, not a separate browser origin: it deliberately uses only its own scoped service-worker cache and does not import game code, access game profiles or open the game IndexedDB database. Strong origin isolation would require a distinct hostname.

If deployment is blocked by Pages settings, the build job still creates a downloadable artifact. The main game remains unaffected.
