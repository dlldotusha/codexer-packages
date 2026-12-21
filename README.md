# codexer packages

Install [codexer](https://github.com/dlldotusha/codexer) from these project-maintained Linux repositories. Install Codex CLI separately. Check the build with `codexer --version`, then use `codexer login` and `codexer`.

This snapshot contains **v0#c1da31c**. Package tools report the numeric version `0.0.0` with a packaging revision. A different build with the same numeric version may require an explicit reinstall. [Source archive](codexer-source.tar.gz) · [Source commit](https://github.com/dlldotusha/codexer/tree/c1da31c3c8ee42b86169474b11047fb3b77c199a228fd99560af7df6e6eabcdd) · [AGPLv3](LICENSE)

Review the signing keys before trusting this repository. For APT, DNF, Zypper and pacman, the OpenPGP fingerprint is `024F5EE7F40469703777DEF5079EB45887BC3FE1`. Run these commands in a new directory as an ordinary user before following the section for your system.

```sh
base=https://raw.githubusercontent.com/dlldotusha/codexer-packages/main
curl -fsSLo codexer.asc "$base/keys/codexer.asc" &&
  echo 'f908c977500abdb815164b7900a2dcd164f4ba4a85b9a318a6c382cfbd8241f5  codexer.asc' | sha256sum -c -
```

Continue only if the checksum matches. On systems with a root shell, omit `sudo`.

## Debian and Ubuntu

```sh
sudo install -Dm644 codexer.asc /etc/apt/keyrings/codexer.asc
echo "deb [signed-by=/etc/apt/keyrings/codexer.asc] $base/apt ./" | sudo tee /etc/apt/sources.list.d/codexer.list
sudo apt update && sudo apt install codexer
```

## Fedora and other DNF systems

```sh
sudo install -Dm644 codexer.asc /etc/pki/rpm-gpg/RPM-GPG-KEY-codexer
sudo tee /etc/yum.repos.d/codexer.repo >/dev/null <<'EOF'
[codexer]
name=codexer
baseurl=https://raw.githubusercontent.com/dlldotusha/codexer-packages/main/rpm/$basearch/
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-codexer
EOF
sudo dnf install codexer
```

## openSUSE

```sh
sudo rpm --import codexer.asc
sudo zypper addrepo --refresh "$base/rpm/$(uname -m)/" codexer
sudo zypper refresh codexer && sudo zypper install codexer
```

## Arch Linux

```sh
sudo pacman-key --add codexer.asc
sudo pacman-key --lsign-key 024F5EE7F40469703777DEF5079EB45887BC3FE1
```

Append these lines to `/etc/pacman.conf` once. Run `sudo pacman -Syu codexer` to update the system and install codexer.

```ini
[codexer]
SigLevel = Required
Server = https://raw.githubusercontent.com/dlldotusha/codexer-packages/main/pacman/$arch
```

## Void Linux

Check the key fingerprint when prompted. It should be `df:a2:94:6c:e9:aa:8b:ab:12:15:92:9b:ff:ef:47:e0`.

```sh
sudo xbps-install -S -R "https://raw.githubusercontent.com/dlldotusha/codexer-packages/main/xbps/$(xbps-uhelper arch)" codexer
```

## Alpine Linux

Run as root. The key must retain the filename `codexer.rsa.pub`.

```sh
base=https://raw.githubusercontent.com/dlldotusha/codexer-packages/main
wget -O codexer.rsa.pub "$base/keys/codexer.rsa.pub" &&
  echo 'fa94482c6be4c3b89fd5d9bc0cf194f041ef88c9ff1e5c9c172e0b316d666a4e  codexer.rsa.pub' | sha256sum -c - &&
  cp codexer.rsa.pub /etc/apk/keys/ &&
  apk add --repository "$base/apk" codexer
```

## opkg with usign

Run `opkg print-architecture` first. The example uses `x86_64`. Replace it only with an exact match from the [opkg directory](opkg). Run as root on a system with signature checking enabled.

```sh
base=https://raw.githubusercontent.com/dlldotusha/codexer-packages/main
arch=x86_64
wget -O opkg.pub "$base/keys/opkg.pub" &&
  echo 'b24c928822c579aaf549545b3cd7f924fbf54addbdf125107daae02af94d31fc  opkg.pub' | sha256sum -c - &&
  cp opkg.pub /etc/opkg/keys/6e39b4687128f8eb &&
  echo "src/gz codexer $base/opkg/$arch" > /etc/opkg/codexer.conf &&
  opkg update && opkg install codexer
```

## Available packages

| Format | Architecture names |
| --- | --- |
| [APT](apt) | amd64, arm64, armhf, i386, loong64, ppc64, ppc64el, riscv64 |
| [RPM](rpm) | aarch64, armv6hl, armv7hl, i686, loongarch64, ppc64, ppc64le, riscv64, x86_64 |
| [pacman](pacman) | aarch64, armv6h, armv7h, i686, loong64, powerpc64, powerpc64le, riscv64, x86_64 |
| [XBPS](xbps) | aarch64, aarch64-musl, armv7l, armv7l-musl, i686, x86_64, x86_64-musl |
| [apk](apk) | aarch64, armhf, armv7, loongarch64, ppc64, ppc64le, riscv64, x86, x86_64 |
| [opkg](opkg) | arm64, armhf, i386, loong64, ppc64, ppc64el, riscv64_generic, x86_64 |

Use the [portable downloads](https://github.com/dlldotusha/codexer/releases) when your package manager reports a different architecture. Codex CLI availability varies by platform.
