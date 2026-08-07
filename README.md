# How to install devkitPro/devkitARM on Android using Termux + proot-distro (ARM64)

I managed to get the official devkitPro toolchain working on an Android phone using Termux + a Debian proot environment on ARM64. This was useful for building GBA homebrew and generating ELF files with symbols for reverse-engineering / recompilation work.

This is not x86 emulation. The toolchain runs natively inside the ARM64 Debian environment provided by `proot-distro`.

## What you need

- An Android device with Termux installed
- `proot-distro`
- A Debian install inside Termux
- Internet access
- Enough storage space for the devkitPro packages

I tested this on a Debian ARM64 proot environment.

## 1) Install Debian inside Termux

Open Termux and run:

```bash
pkg update && pkg upgrade -y
pkg install proot-distro wget git -y
proot-distro install debian
proot-distro login debian
```

If you already have Debian installed, just log in:

```bash
proot-distro login debian
```

## 2) Update Debian and install basic tools

Inside Debian, run:

```bash
apt update
apt install -y apt-transport-https wget ca-certificates
```

## 3) Fix the `/etc/mtab` issue in proot

On my setup, `dkp-pacman` failed at first because it could not read `/etc/mtab` inside proot.

If you get this error later, create a symlink:

```bash
ln -s /proc/mounts /etc/mtab
```

If `/etc/mtab` already exists, you can skip this.

## 4) Download the devkitPro key

This is the part that matters: `apt.devkitpro.org` may return a Cloudflare block if you use a plain `wget` or `curl`.
The fix was to use the same User-Agent that the devkitPro installer uses.

Run:

```bash
mkdir -p /usr/share/keyring
wget -U "dkp apt" \
  -O /usr/share/keyring/devkitpro-pub.gpg \
  https://apt.devkitpro.org/devkitpro-pub.gpg
```

If this returns "200 OK", you are good.

## 5) Add the devkitPro repository

Create the repository list:

```bash
echo "deb [signed-by=/usr/share/keyring/devkitpro-pub.gpg] https://apt.devkitpro.org stable main" > /etc/apt/sources.list.d/devkitpro.list
```

Then update package lists:

```bash
apt update
```

## 6) Install devkitPro pacman

Now install the package manager used by devkitPro:

```bash
apt install -y devkitpro-pacman
```

If that finishes successfully, you now have `dkp-pacman`.

## 7) Install the GBA toolchain

Use the GBA development group:

```bash
dkp-pacman -S gba-dev
```

When it shows the group list, just press Enter to accept the default selection.
Do not type "all" manually at that prompt, because it will be treated as invalid input.

If asked to proceed, answer:

```text
Y
```

This installs things like:

- `devkitARM`
- `libgba`
- `libtonc`
- `maxmod-gba`
- `grit`
- `mmutil`
- `gba-tools`

## 8) Load the environment variables

The installer tells you to source the devkit environment file:

```bash
source /etc/profile.d/devkit-env.sh
```

On my setup, I also needed to make sure `devkitARM/bin` came before `/usr/bin` in `PATH`, so I added this to `~/.bashrc`:

```bash
source /etc/profile.d/devkit-env.sh
export PATH=/opt/devkitpro/devkitARM/bin:/opt/devkitpro/tools/bin:$PATH
```

Then reload the shell:

```bash
source ~/.bashrc
```

## 9) Verify the installation

Check the compiler:

```bash
which arm-none-eabi-gcc
arm-none-eabi-gcc --version
```

You should see the devkitARM compiler, not the Debian one.

Expected result:

```text
/opt/devkitpro/devkitARM/bin/arm-none-eabi-gcc
arm-none-eabi-gcc (devkitARM) 16.1.0
```

You can also test the tools:

```bash
grit --version
mmutil
gbafix --help
```

If `grit` complains about missing source files, that is normal — it just means the tool is installed and waiting for input.

## 10) Test it with a GBA project

After that, you can build a GBA homebrew project normally:

```bash
make
```

On my setup, I successfully compiled a GBA homebrew project and got both the `.gba` and `.elf` outputs.

To extract symbols from the ELF:

```bash
arm-none-eabi-nm -n game.elf > symbols.txt
```

Or:

```bash
arm-none-eabi-objdump -t game.elf > symbols.txt
```

That is especially useful for reverse-engineering and recompilation work, because the `.elf` keeps the symbol table, while the final `.gba` does not.

## Troubleshooting

### Cloudflare blocks the key download

Use:

```bash
wget -U "dkp apt" -O /usr/share/keyring/devkitpro-pub.gpg https://apt.devkitpro.org/devkitpro-pub.gpg
```

### `dkp-pacman` complains about `/etc/mtab`

Create:

```bash
ln -s /proc/mounts /etc/mtab
```

### The wrong `arm-none-eabi-gcc` is being used

Make sure this is in your shell startup file:

```bash
export PATH=/opt/devkitpro/devkitARM/bin:/opt/devkitpro/tools/bin:$PATH
```

### `grit --version` prints "No source files"

That is fine. It means `grit` is installed.

## Result

At the end, you get:

- devkitARM working on Android ARM64
- GBA tools installed
- `grit`, `mmutil`, `gbafix`
- a native ARM64 Debian environment inside Termux
- the ability to compile GBA homebrew and extract ELF symbol tables

This was a lot simpler than trying to emulate x86 or run Windows on the phone.
