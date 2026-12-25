# Lemmeo CLI releases

Downloads of the **Lemmeo CLI**, the coding agent for your terminal, from the makers of [Lemmeo](https://lemmeo.web.app). On its own it
works with the models on your computer, for example those of Ollama. `lemmeo login` connects it to your Lemmeo account; the models of the
Lemmeo packages run in the Lemmeo app. Each release is one self-contained program: no Node, Bun or Python needed.

Latest release: <https://github.com/teminali/lens-releases/releases/latest>

## Install

```
curl -fsSL https://raw.githubusercontent.com/teminali/lens-releases/main/install.sh | sh
```

It verifies the signature and checksum, then puts the program in `~/.local/bin` as `lens`, with the command `lemmeo` beside it. Run it
again to update. It needs `curl`, `openssl`, `tar` and `shasum`, and `python3` or `jq` to read one file. The program itself needs none of
them.

## For installers (Lemmeo reads this)

`latest.json` in the latest release lists the version and, per platform, the file, its size and sha256. The file lies beside `latest.json`;
a release may also name its full address (`url`). `latest.json.sig` is a base64 ed25519 signature of `latest.json`. The public key is
`release-public-key.pem` in this repository.

```
curl -sL https://github.com/teminali/lens-releases/releases/latest/download/latest.json -o latest.json
curl -sL https://github.com/teminali/lens-releases/releases/latest/download/latest.json.sig | base64 -d > sig.bin
openssl pkeyutl -verify -pubin -inkey release-public-key.pem -rawin -in latest.json -sigfile sig.bin
```

Then check the sha256 of the downloaded archive against `latest.json` (and `SHA256SUMS.txt`). Reject anything that does not match.
