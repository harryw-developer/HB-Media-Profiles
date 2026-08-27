# Releasing a new version

Builds here are cut by hand. The upstream project builds on GitHub Actions, but
pushing a workflow file needs the `workflow` OAuth scope, which the `gh` login on
this machine does not have — see [CI instead of this](#ci-instead-of-this) at the
bottom if you would rather set that up.

You need the .NET 9 SDK. It is installed via Homebrew as a keg-only formula, so it
is not on `PATH` by default:

```bash
export PATH="/usr/local/opt/dotnet@9/bin:$PATH"
export DOTNET_ROOT="/usr/local/opt/dotnet@9/libexec"
```

## 1. Bump the version

Both fields in `Jellyfin.Profiles.csproj`, and they must agree:

```xml
<Version>1.5.2</Version>
<InformationalVersion>1.5.2</InformationalVersion>
```

Jellyfin requires a purely numeric assembly version, so a pre-release label can
only live in `InformationalVersion`.

## 2. Add the manifest entry

A new object at the **top** of `versions[]` in `manifest.json`. Note the trailing
`.0` — Jellyfin matches on the four-part version, and the tag has three parts:

```json
{
  "version": "1.5.2.0",
  "changelog": "What changed.",
  "targetAbi": "10.11.0.0",
  "sourceUrl": "https://github.com/harryw-developer/HB-Media-Profiles/releases/download/v1.5.2/Jellyfin.Profiles.zip",
  "checksum": "0",
  "timestamp": "2026-09-01T00:00:00Z"
}
```

Leave `checksum` as `"0"` for now — step 4 fills it in with a value that has been
checked against the published file.

## 3. Build and package

```bash
dotnet build -c Release
mkdir -p dist && rm -f dist/Jellyfin.Profiles.zip
zip -j dist/Jellyfin.Profiles.zip bin/Release/net9.0/Jellyfin.Profiles.dll
```

The zip must contain the DLL at its root, with no directory prefix — that is what
`-j` is for. Jellyfin unpacks it straight into the plugin folder.

Worth confirming the web assets actually made it in, since they are embedded
resources and a stale build looks identical from the outside:

```bash
grep -qaF "HB_BRAND_NAME = 'HB Media'" bin/Release/net9.0/Jellyfin.Profiles.dll && echo ok
```

## 4. Publish, then stamp the checksum

Publish first and hash what GitHub actually served. Hashing the local file and
trusting the upload to match is how a release ends up advertising a checksum that
does not correspond to the bytes anyone downloads.

```bash
git push origin main
gh release create v1.5.2 dist/Jellyfin.Profiles.zip \
  --target main --title "v1.5.2" --notes "What changed."

curl -fsSL https://github.com/harryw-developer/HB-Media-Profiles/releases/download/v1.5.2/Jellyfin.Profiles.zip -o /tmp/published.zip
md5 -q /tmp/published.zip
```

Put that value in the `checksum` field, then commit and push `manifest.json`.
Jellyfin refuses the install on a mismatch, so a wrong value here reads to the
user as a broken plugin rather than a bad manifest.

`raw.githubusercontent.com` is CDN-cached for a few minutes, so a server that
polled during the window will keep offering the old list until it re-reads.

## CI instead of this

To build on GitHub Actions rather than locally, grant the scope once:

```bash
gh auth refresh -s workflow
```

Then restore a release workflow under `.github/workflows/`. Upstream's is at
[AHouseOfBards/Bonfire-JellyProfiles](https://github.com/AHouseOfBards/Bonfire-JellyProfiles/blob/main/.github/workflows/release.yml);
it expects both a `main` and a `beta` branch and fails the run if `beta` is
missing, so drop the branch-juggling steps or create the branch.
