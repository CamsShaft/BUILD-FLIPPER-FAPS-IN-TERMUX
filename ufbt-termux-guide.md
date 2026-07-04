# Building Flipper Zero FAPs on Android with Termux & ufbt

**No PC required.** This guide documents how to set up `ufbt` (micro Flipper Build Tool) in Termux on a stock Android phone to compile Flipper Zero application packages (`.fap` files) entirely on-device.

Tested on a Samsung Galaxy S22 (SM-S901W, Snapdragon 8 Gen 1) running Termux.

---

## The Problem

ufbt downloads a pre-built ARM cross-compilation toolchain (`arm-none-eabi-gcc`) compiled for standard Linux with glibc. Termux runs on Android's Bionic libc with a non-standard filesystem layout (`/data/data/com.termux/...`). Every ELF binary in the toolchain expects `/lib/ld-linux-aarch64.so.1` as its dynamic linker — which doesn't exist on Android.

The solution: install Termux's glibc compatibility layer, then create wrapper scripts around every toolchain binary so they run through glibc's linker. **Do not use `patchelf`** — it corrupts the toolchain binaries and causes segfaults.

---

## Prerequisites

- Android phone (aarch64)
- [Termux](https://f-droid.org/en/packages/com.termux/) installed from F-Droid (not Google Play)
- Internet connection

---

## Step 1: Install Base Packages

```bash
pkg update && pkg upgrade -y
pkg install python python-pip git file -y
```

## Step 2: Install Termux glibc Compatibility Layer

```bash
pkg install glibc-repo -y
pkg install glibc-runner -y
```

This installs a full glibc environment under `$PREFIX/glibc/` (`/data/data/com.termux/files/usr/glibc/`), including the critical dynamic linker `ld-linux-aarch64.so.1`.

Verify:

```bash
ls /data/data/com.termux/files/usr/glibc/lib/ld-linux-aarch64.so.1
```

## Step 3: Install ufbt

```bash
pip install ufbt
```

## Step 4: Initialize ufbt and Download the Toolchain

```bash
ufbt update
```

This downloads the Flipper Zero SDK. However, it may not download the toolchain automatically. If `~/.ufbt/toolchain/` is empty or missing, run:

```bash
ufbt -h
```

This triggers the toolchain download. You'll likely see an error about `python3` not being found — that's expected and fixed in the next step.

Verify the toolchain exists:

```bash
ls ~/.ufbt/toolchain/aarch64-linux/bin/arm-none-eabi-gcc
ls ~/.ufbt/toolchain/aarch64-linux/libexec/gcc/arm-none-eabi/12.3.1/cc1
ls ~/.ufbt/toolchain/aarch64-linux/arm-none-eabi/bin/as
```

## Step 5: Fix the Toolchain Python Symlink

The toolchain ships its own Python 3.11 (a glibc binary that won't run). Replace it with Termux's Python:

```bash
rm ~/.ufbt/toolchain/aarch64-linux/bin/python3
rm ~/.ufbt/toolchain/aarch64-linux/bin/python3.11
ln -s /data/data/com.termux/files/usr/bin/python3 ~/.ufbt/toolchain/aarch64-linux/bin/python3
```

## Step 6: Wrap All Toolchain Binaries

**This is the critical step.** We create wrapper scripts that invoke each binary through glibc's dynamic linker. This avoids the Bionic/glibc incompatibility without modifying the binaries themselves.

**Do NOT use `patchelf` on these binaries.** It corrupts the ELF segment layout and causes segfaults. Wrappers are the only reliable method.

```bash
GLIBC_LIB="/data/data/com.termux/files/usr/glibc/lib"
TOOLCHAIN_LIB="$HOME/.ufbt/toolchain/aarch64-linux/lib"

# === Wrap bin/ (arm-none-eabi-gcc, g++, ld, as, etc.) ===
BIN="$HOME/.ufbt/toolchain/aarch64-linux/bin"
for f in "$BIN"/arm-none-eabi-*; do
  [ -f "$f" ] || continue
  file "$f" | grep -q "ELF" || continue
  mv "$f" "${f}.real"
  cat > "$f" <<WRAPPER
#!/data/data/com.termux/files/usr/bin/bash
exec $GLIBC_LIB/ld-linux-aarch64.so.1 \\
  --library-path "$GLIBC_LIB:$TOOLCHAIN_LIB" \\
  "${f}.real" "\$@"
WRAPPER
  chmod +x "$f"
  echo "wrapped bin: $(basename $f)"
done

# === Wrap libexec/ (cc1, cc1plus, collect2, lto-wrapper, lto1) ===
# NOTE: Do NOT wrap liblto_plugin.so — it's a shared library, not an executable
LIBEXEC="$HOME/.ufbt/toolchain/aarch64-linux/libexec/gcc/arm-none-eabi/12.3.1"
for f in "$LIBEXEC"/*; do
  [ -f "$f" ] || continue
  # Skip shared libraries
  case "$(basename $f)" in *.so|*.so.*) continue ;; esac
  file "$f" | grep -q "ELF" || continue
  mv "$f" "${f}.real"
  cat > "$f" <<WRAPPER
#!/data/data/com.termux/files/usr/bin/bash
exec $GLIBC_LIB/ld-linux-aarch64.so.1 \\
  --library-path "$GLIBC_LIB:$TOOLCHAIN_LIB" \\
  "${f}.real" "\$@"
WRAPPER
  chmod +x "$f"
  echo "wrapped libexec: $(basename $f)"
done

# === Wrap arm-none-eabi/bin/ (as, ld, ar, nm, objcopy, etc.) ===
CROSS_BIN="$HOME/.ufbt/toolchain/aarch64-linux/arm-none-eabi/bin"
for f in "$CROSS_BIN"/*; do
  [ -f "$f" ] || continue
  file "$f" | grep -q "ELF" || continue
  mv "$f" "${f}.real"
  cat > "$f" <<WRAPPER
#!/data/data/com.termux/files/usr/bin/bash
exec $GLIBC_LIB/ld-linux-aarch64.so.1 \\
  --library-path "$GLIBC_LIB:$TOOLCHAIN_LIB" \\
  "${f}.real" "\$@"
WRAPPER
  chmod +x "$f"
  echo "wrapped cross-bin: $(basename $f)"
done
```

### What Gets Wrapped

There are **three separate directories** of ELF binaries in the toolchain. Missing any of them causes different errors:

| Directory | Contains | Error if missing |
|-----------|----------|-----------------|
| `bin/` | `arm-none-eabi-gcc`, `g++`, etc. | `cannot execute` / `No such file or directory` |
| `libexec/gcc/.../12.3.1/` | `cc1`, `cc1plus`, `collect2` | `cannot execute cc1` |
| `arm-none-eabi/bin/` | `as`, `ld`, `ar`, `objcopy` | `cannot execute as` |

**Important:** `liblto_plugin.so` in `libexec/` is a shared library, not an executable. Do not wrap it. If you accidentally wrap it, restore it: `mv liblto_plugin.so.real liblto_plugin.so`

## Step 7: Install Python Dependencies

```bash
pip install colorlog heatshrink2 pyelftools scons pillow
```

| Package | Required for |
|---------|-------------|
| `colorlog` | Build script logging |
| `heatshrink2` | Icon/asset compression |
| `pyelftools` | FAP post-processing (the `FASTFAP` step) |
| `scons` | Required outside of the ~/.ufbt directory as a separate binary because I didn't feel like debugging more and it's a simple fix |
| `pillow` | Used to cover your face and scream into because all the error says if you don't have it is "convert: No such file or directory" leaving you to somehow figure it out or "just know what that error means" |

## Step 8: Build!

Clone or download a FAP source and build it:

```bash
cd ~
git clone https://github.com/user/some-flipper-app.git
cd some-flipper-app
ufbt
```

A successful build looks like:

```
scons: Entering directory '...'
        CC      ...
        LINK    ...
        FAP     ...
        FASTFAP ...
        APPCHK  ...some-flipper-app.fap
                Target: 7, API: 87.1
```

Your compiled `.fap` file will be in the `dist/` directory.

## Step 9: Deploy to Flipper Zero

Connect your Flipper via USB OTG and use the serial terminal or `ufbt` to deploy:

```bash
ufbt launch
```

Or manually copy the `.fap` file to your Flipper's SD card under `/ext/apps/`.

---

## Troubleshooting

### `cannot execute cc1` / `cannot execute as`
You missed wrapping one of the three binary directories. Re-run the appropriate wrapping loop from Step 6.

### `liblto_plugin.so: invalid ELF header`
You accidentally wrapped the shared library. Fix:
```bash
LIBEXEC="$HOME/.ufbt/toolchain/aarch64-linux/libexec/gcc/arm-none-eabi/12.3.1"
mv "$LIBEXEC/liblto_plugin.so.real" "$LIBEXEC/liblto_plugin.so"
```

### `Segmentation fault` from cc1
The binary was corrupted by `patchelf`. Re-download the toolchain (`rm -rf ~/.ufbt/toolchain` then `ufbt -h`) and re-apply wrappers from Step 6. **Never use `patchelf` on these binaries.**

### `No module named 'colorlog'` / `'heatshrink2'` / `'elftools'`
```bash
pip install colorlog heatshrink2 pyelftools
```

### `python3: No such file or directory`
The toolchain's Python symlink is broken. Fix:
```bash
rm ~/.ufbt/toolchain/aarch64-linux/bin/python3
ln -s /data/data/com.termux/files/usr/bin/python3 ~/.ufbt/toolchain/aarch64-linux/bin/python3
```

### `CANNOT LINK EXECUTABLE "python3": library "ld-linux-aarch64.so.1" not found`
You have `LD_PRELOAD` set to glibc's libc.so.6 globally — this poisons Termux's own Bionic binaries. Clear it immediately:
```bash
unset LD_PRELOAD
unset -f ufbt  # Remove any shell function overriding ufbt
```
Check all shell startup files for stale glibc references:
```bash
grep -r "glibc\|LD_PRELOAD" ~/.bashrc ~/.profile ~/.bash_profile ~/.zshrc 2>/dev/null
```
**Do not use `LD_PRELOAD` with glibc in Termux.** The wrapper scripts in Step 6 handle everything.

### `ufbt update` says "SDK is up-to-date" but toolchain is missing
ufbt tracks the SDK and toolchain separately. Force re-download:
```bash
rm -rf ~/.ufbt/current ~/.ufbt/toolchain
ufbt update
ufbt -h  # May be needed to trigger toolchain download
```
Then re-apply Steps 5 and 6.

### After `ufbt update`, wrappers disappear
ufbt may replace the toolchain on update. You'll need to re-apply Steps 5 and 6 after each SDK/toolchain update.

---

## What's Happening Under the Hood

The wrapper scripts work by invoking each glibc-linked binary through glibc's own dynamic linker (`ld-linux-aarch64.so.1`) with an explicit `--library-path` pointing to glibc's libraries. When `arm-none-eabi-gcc` needs to run `cc1`, it `execv`s the path — which is now a bash script that chains through the glibc linker to the real `.real` binary. The cross-compiled ARM output isn't affected since it targets bare-metal Cortex-M, not Linux.

```
ufbt (Python, Bionic) 
  → arm-none-eabi-gcc (wrapper script)
    → ld-linux-aarch64.so.1 → arm-none-eabi-gcc.real (glibc)
      → cc1 (wrapper script)
        → ld-linux-aarch64.so.1 → cc1.real (glibc)
      → as (wrapper script)
        → ld-linux-aarch64.so.1 → as.real (glibc)
      → collect2 → ld (wrapper script)
        → ld-linux-aarch64.so.1 → ld.real (glibc)
  → Output: ble_spam.fap (ARM Cortex-M4 binary for Flipper Zero)
```

---

## Credits

Figured out through extensive trial and error on a Samsung Galaxy S22 running Termux — no PC, no proot, no virtual machines. Just raw stubbornness.
