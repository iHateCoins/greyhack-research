# Greyline research publishing site

This repository publishes the isolated Greyline SLM lab. Development remains in `iHateCoins/Hacking-Sim`, branch `research/llm`. No live game code or save data belongs here.

Enable Settings → Pages → Build and deployment → Source: GitHub Actions. Then run the Publish SLM lab workflow in Actions. The build pins an upstream research commit and packages the model and inference runtime into the Pages artifact. No external inference service is used.
