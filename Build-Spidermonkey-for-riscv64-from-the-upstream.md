# Spidermonkey build doc

*The original text comes from [Building firefox on Linux](https://firefox-source-docs.mozilla.org/setup/linux_build.html#system-preparation)*

## 1. Get code

```jsx
git clone https://github.com/mozilla/gecko-dev.git
```

## 2. ****System preparation****

### ****Install Python****

For Debian-based Linux (such as Ubuntu): 

```jsx
sudo apt-get install curl python3 python3-dev python3-pip
```

For Fedora Linux: 

```jsx
sudo dnf install python3 python3-devel python3-pip
```

### ****Install Mercurial****

```jsx
python3 -m pip install --user mercurial
```

If your shell is showing command not found: hg, then Python’s packages aren’t being found in the $PATH. You can resolve this by doing the following and restarting your shell:

```jsx
# If you're using zsh
echo "export PATH=\"$(python3 -m site --user-base)/bin:$PATH\"" >> ~/.zshenv

# If you're using bash
echo "export PATH=\"$(python3 -m site --user-base)/bin:$PATH\"" >> ~/.bashrc

# If you're using a different shell, follow its documentation to see
# how to configure your PATH. Ensure that `$(python3 -m site --user-base)/bin`
# is prepended.
```

## Get clang for riscv64

 Download clang from chromium

output-dir is $HOME/clang.

```jsx
curl -s https://raw.githubusercontent.com/chromium/chromium/main/tools/clang/scripts/update.py | python3 - --output-dir=$HOME/clang
```

## 3. Build

****Setting up a MOZCONFIG****

First, we will create a `MOZCONFIG`file and put a riscv64 build config into it look like this:

```jsx
# Build only the JS shell
ac_add_options --enable-application=js

# Enable optimization for speed
ac_add_options --enable-optimize

# Disable debug checks to better match a release build of Firefox.
ac_add_options --disable-debug

# Use a separate objdir for optimized builds to allow easy
# switching between optimized and debug builds while developing.
mk_add_options MOZ_OBJDIR=@TOPSRCDIR@/obj-opt-@CONFIG_GUESS@

ac_add_options --target=riscv64-unknown-linux-gnu
ac_add_options --disable-bootstrap
ac_add_options --disable-rust-simd
ac_add_options --enable-jit
```
For more information about cofig, refer to https://firefox-source-docs.mozilla.org/js/build.html#setting-up-a-mozconfig

### Build zlib

Spidermonkey needs zlib, so we first build zlib for riscv64

```jsx
git clone git@github.com:madler/zlib.git
cd zlib
export CC=riscv64-unknown-linux-gnu-gcc
export CXX=riscv64-unknown-linux-gnu-g++
export CFLAGS=-fPIC 
export CXXFLAGS=-fPIC
./configure --prefix=$HOME/zlib
make install
```

## Build Spidermonkey

```jsx
cd gecko-dev/
export MOZCONFIG=<PATH to mozconfig file>
export CC=$HOME/clang/bin/clang
export CXX=$HOME/clang/bin/clang++
export LDFLAGS=-L$HOME/zlib/lib/
export CXXFLAGS="-I$HOME/zlib/include"
export CFLAGS="-I$HOME/zlib/include"

./mach build
```