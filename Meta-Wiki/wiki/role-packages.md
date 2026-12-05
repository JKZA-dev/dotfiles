# Role: packages

`tasks/main.yml` loads `vars/<distribution>.yml`, computes `packages_groups` once, then includes `tasks/<distribution>.yml`.

```yaml
packages_native: { base, desktop, desktop_heavy, gaming } # dnf or Homebrew formulae
packages_apps:   { base, desktop, desktop_heavy, gaming } # Flatpak or casks
```

## Fedora
Enables RPM Fusion free and nonfree and the Fedora third-party repositories, installs everything in one `dnf5` transaction, adds Flathub and its apps, and unpacks JetBrains Mono Nerd Font into `~/.local/share/fonts`. Steam comes from RPM Fusion nonfree. Microsoft Edge remains as a commented-out entry.

RPM Fusion's release RPMs are installed from URLs and carry their own signing keys, so `dnf5` cannot verify them on a fresh system. The role therefore installs `distribution-gpg-keys` from the Fedora repositories first and imports `RPM-GPG-KEY-rpmfusion-{free,nonfree}-fedora-<version>` from `/usr/share/distribution-gpg-keys/rpmfusion/`, keeping the GPG check on. Right after a new Fedora release that package can lag behind; the key import then fails with a missing file instead of skipping verification.

Node.js for the Neovim toolchain is requested as `/usr/bin/node` and `/usr/bin/npm`, not as `nodejs`/`npm`. Fedora ships several Node streams (`nodejs22-bin`, `nodejs26-bin`, ...) that conflict over the unversioned `node`; the `nodejs` package forces the default stream and fails to resolve when another stream already provides it. File paths are satisfied by whichever stream is installed, and on a fresh system dnf picks a provider itself.

## macOS
Homebrew formulae and casks, without `become`.

## Toggles
`packages_heavy`, `packages_flatpak`, `packages_rpmfusion`, see `defaults/main.yml`.
