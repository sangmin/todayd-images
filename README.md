# todayd-images

The images a todayd app accepts for a hosted pod.

A hosted pod runs in an AWS Nitro sandbox. Before an app sends it anything, it asks the sandbox for an attestation document signed by AWS and checks the measurements in it. `images.json` is the list it checks against:

- `images`: the good images, newest first. `pcr0` is the image's measurement (PCR0, SHA-384, hex), `commit` the commit of the source it was built from, `listed` the day it was put here.
- `devices`: the measurement of the devices a sandbox boots with (PCR5).

An app reads this file straight from GitHub when a sandbox shows an image it doesn't know, and takes the image only if it is here. So every image any app would accept is in this file, for everyone to see, and this repository's history is every change to it.

The entries listed on 2026-12-16 were carried over from the list the apps shipped with until then, and name no commit.
