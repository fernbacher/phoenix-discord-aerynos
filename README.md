# Discord Phoenix for AerynOS

This repo packages the [FLWC Discord Phoenix build](https://aur.flwc.cc/packages/discord-phoenix-bin)
for AerynOS `x86_64`. It uses the same setup as my
[Helium repo](https://github.com/fernbacher/helium-aerynos): GitHub Actions
checks for a new build once a day and publishes the `.stone` package and
moss index under Releases.

This is an unofficial Discord development build. Boulder checks the
download against FLWC's SHA-256. FLWC does not provide a Discord signature.
The package leaves out StreamDisguise.

## Install

Wait for `stone.index` to appear in the `repository` release, then run:

```bash
sudo moss repo add phoenix \
  https://github.com/fernbacher/discord-phoenix-aerynos/releases/download/repository/stone.index \
  -p 50 -c "Discord Phoenix"
sudo moss pkg add discord-phoenix-bin
```

If you use `/etc/moss/system-model.kdl`, add the repo URL to `repositories`
and `discord-phoenix-bin` to `packages` instead. Run `sudo moss sync --update`
to apply the change.

After setup, `sudo moss sync --update` also updates Phoenix.

If you're switching from the standalone install, close Phoenix and remove
`~/.local/share/applications/com.discord.libdiscord.desktop` if it points to
the old copy. The moss package supplies the same desktop ID for the panel
pin. Once the new launcher works, you can remove the old program directory
at `~/.local/opt/discord-phoenix`. Keep your Phoenix settings and data.

## Local build

Run `python3 prepare_recipe.py` to update the recipe from the FLWC listing.
Then build it with Boulder:

```bash
boulder profile add --repo \
  name=unstable,base-uri=https://cdn.aerynos.dev/,channel=main,version=stream/unstable,arch=x86_64,priority=0 \
  phoenix-x86_64
mkdir -p repository-output
boulder build --profile phoenix-x86_64 --output "$PWD/repository-output" stone.yaml
(cd repository-output && moss index)
```
