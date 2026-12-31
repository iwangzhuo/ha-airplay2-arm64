# ha-airplay2-arm64

ARM64/AMD64 multi-platform rebuild of [haimca/AirPlay2](https://github.com/haimca/AirPlay2).

## What this overlay changes

- Publishes a multi-platform image to `ghcr.io/iwangzhuo/ha-airplay2`.
- Restricts the app manifest to `aarch64` and `amd64`, matching the workflow platforms.
- Bumps the app version to `0.1.8` so Home Assistant does not reuse the broken `0.1.7` image tag.
- Sets `legacy: true` because this custom Buildx workflow does not add the per-architecture Home Assistant image labels.
- Keeps the original app slug (`airplay2`) and its Shairport Sync/NQPTP/supervisord implementation.

Before building, remove the upstream Dockerfile line `RUN git config --global http.sslverify false`; disabling TLS certificate verification is unnecessary and weakens source-download security. The upstream Dockerfile is otherwise intentionally retained: Debian's official `bookworm-slim` base and apt packages resolve for the target platform during a Buildx multi-platform build. The original failure was the published image manifest pointing to `linux/amd64` on an ARM64 host, not an instruction to emulate x86 at runtime.

## Apply to your fork

1. Fork `https://github.com/haimca/AirPlay2` into the GitHub account `iwangzhuo`.
2. Rename the fork to `ha-airplay2-arm64` (Settings -> General -> Repository name).
3. Keep the upstream files, especially `Dockerfile`, `apply-config.sh`, `start-dbus.sh`, `supervisord.conf`, and `shairport-sync.conf`.
4. Replace the root `config.yaml` with the one in this overlay.
5. Replace the root `repository.yaml` with the one in this overlay.
6. Add `.github/workflows/build-and-push.yml` from this overlay.
7. Commit to `main`. GitHub Actions builds and pushes the multi-platform image.
8. In the GitHub package page for `ghcr.io/iwangzhuo/ha-airplay2`, change package visibility to Public after the first successful push.

## Important validation before installing

In GitHub Actions, wait for the workflow to finish successfully. Then verify the manifest:

```bash
docker buildx imagetools inspect ghcr.io/iwangzhuo/ha-airplay2:0.1.8
```

It must list both `linux/arm64` and `linux/amd64`.

## Install in Home Assistant

Add this repository under Settings -> Apps -> Repositories:

`https://github.com/iwangzhuo/ha-airplay2-arm64`

Then refresh the Apps store. Install/update `Airplay 2 for Home Assistant`. The app slug remains `airplay2`; the new image tag is `0.1.8`.

If HA still has the broken app installed, stop it first. After the new repository is added and the new `0.1.8` version appears, update/reinstall from the new repository. Do not manually pull `0.1.7`.

## Notes

- This overlay does not claim the resulting image has been run-tested on your Pi. The Actions build and manifest check validate the architecture packaging; actual AirPlay audio, NQPTP discovery, MQTT and ALSA/HDMI output must still be tested on the Pi.
- Do not commit registry credentials. GitHub Actions uses the automatically provided `GITHUB_TOKEN`.
- The upstream project is MIT licensed; retain its LICENSE and attribution.
