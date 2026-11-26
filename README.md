# Nostr Vault community app store for umbrelOS

This is the umbrelOS community app store for [Nostr Vault](https://nostrvault.app). Nostr Vault keeps a copy of
your notes, lists and media on your Umbrel and serves them to your own devices: a relay, a Blossom media server
and the vault web app in one box, linked to your phone over the FIPS mesh.

## Add the store

1. On your Umbrel, open **App Store**, then the **⋯** menu (top right), then **Community App Stores**.
2. Paste this URL and tap **Add**:

   ```
   https://github.com/btcforplebs/umbrel-app-store
   ```

3. Open **Nostr Vault** from the new store and tap **Install**.

## First run

Open the app. It asks for two things:

- your **npub** (never your nsec: the box never holds your private key), and
- the **setup code**: the password under **Default credentials** on the app's page in umbrelOS (also in the app's
  settings).

The first npub that gives the right code owns the box. Then pair your phone from the box page: scan its code with
Nostr Vault on the phone and check that both show the same words.

The full guide is at [nostrvault.app](https://nostrvault.app/start/umbrel.html).

## Backups

umbrelOS backups leave out the box's mesh key (`data/mesh/key`, with the old `npub` and `status.json` beside it).
After a restore the box makes a new key and npub, so pair the box with your phone again.

## What is in here

| Path | What |
|---|---|
| `umbrel-app-store.yml` | The store's id (`nostrvault`) and name |
| `nostrvault-nostr-vault/umbrel-app.yml` | The app's listing |
| `nostrvault-nostr-vault/docker-compose.yml` | The box image from [btcforplebs/nostr-vault](https://github.com/btcforplebs/nostr-vault) (`linux/Dockerfile`), pinned by its multi-arch digest |

The app uses host networking so the mesh can offer your devices the box's real LAN address.

## Updating (maintainers)

Each Nostr Vault Linux release publishes `ghcr.io/btcforplebs/nostr-vault-linux:<version>` and writes its index
digest into the release notes. Bump `image:` in `docker-compose.yml` to `<version>@sha256:<digest>`, set `version`
and `releaseNotes` in `umbrel-app.yml`, and push. umbrelOS then offers the update.

## License

MIT, see [LICENSE](LICENSE).
