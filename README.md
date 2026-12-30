# Keynod update feed

[Keynod](https://github.com/OnurrUgur/keynod) looks here for new versions, from v0.6.0 on.

`stable/` holds two small signed files: which key may sign releases (`authorization.json`), and which version is the newest (`manifest.json`). Keynod checks both signatures against a key inside the app, so a changed file is refused. `stable/history/` keeps every file that was ever signed. There are no secrets and no downloads here. The app itself comes from [Keynod's releases](https://github.com/OnurrUgur/keynod/releases).

The files are made with [Verqod](https://github.com/OnurrUgur/verqod). Please open issues in the [Keynod repository](https://github.com/OnurrUgur/keynod/issues).

## For the maintainer

A manifest lasts at most 30 days, an authorization at most 90. A daily check fails, and GitHub sends a mail, 10 days before either ends. If one does end, installed copies simply find no update until it is signed again.

- **New version:** after its release is published, `verqod sign Keynod-<version>.aar --release-key <file> --feed stable`
- **Every month:** `verqod renew --release-key <file> --feed stable`
- **Every 90 days:** `verqod authorize --product dev.keynod.app --root-key <file> --release-public-key <base64> --feed stable`, then `verqod renew`

Then commit and push `stable/`. Never edit `stable/history/`: it decides the next numbers. More in [Keynod's release guide](https://github.com/OnurrUgur/keynod/blob/main/docs/RELEASING.md#the-update-feed).
