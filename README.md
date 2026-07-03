# krmx-builder

Publieke CI-builder voor de KRMX Audio plugins. GitHub Actions is gratis en
onbeperkt op publieke repos; dit repo bevat daarom alleen de workflow. De
broncode blijft privé (kreamart-art/krmx-smplr) en wordt uitgecheckt met een
read-only deploy key (secret `SRC_DEPLOY_KEY`).

Output per run: Windows VST3 (zip + NSIS setup) en Linux VST3 (tar.gz),
als artifacts aan de run. Publicatie naar https://krmx.artnomad.nl gebeurt
via het krmx-updates repo.

Trigger: handmatig (workflow_dispatch), optioneel met een ref van het
source-repo.
