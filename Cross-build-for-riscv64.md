# spidermonkey build

edit mozconfig file

```bash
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
ac_add_options --disable-tests
```

```bash
export MOZCONFIG=/Path/to/mozconfigs/riscv64 ##configs file
export CC=/Path/to/clang  ##can use riscv64-gcc, but debug need clang
export CXX=/Path/to/clang++. ##can use riscv64-gcc
export LDFLAGS=-L/Path/to/zlib/lib/
export CXXFLAGS="-I/Path/to/zlib/include"
export CFLAGS="-I/Path/to/zlib/include"
```

rustc need add riscv64 backend


Spidermonkey need  libzlib

```bash
$ git clone git@github.com:madler/zlib.git
$ export CC=riscv64-unknown-linux-gnu-gcc
$ export CXX=riscv64-unknown-linux-gnu-g++
$ export CFLAGS=-fPIC 
$ export CXXFLAGS=-fPIC
$ ./configure --prefix=/home/luyahan/zlib
$ make install
```