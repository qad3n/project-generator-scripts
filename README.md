# project-generator-scripts

`generategcc` sets up a new C, C++, x86_64 assembly or Rust project the way I like it: git repo, strict compiler warnings or lints, a hello world, and a first build and run.

```sh
./generategcc                       # asks for language and name
./generategcc -n myproject -l cpp -y
```

`-l` takes `c`, `cpp`, `asm` or `rust`. It needs git, plus cmake and gcc for C and C++, cmake, nasm and ld for assembly, or cargo for Rust.

C, C++ and assembly projects get a `build` script. Run `./build` for a release build or `./build Debug`.
