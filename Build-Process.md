The build process is currently really easy its as simple as running

BIOS:

```Rust
cargo build / cargo build --release
```

UEFI:

```
cargo build --features interstellar_os/UEFI / cargo build --release --features interstellar_os/UEFI
```

If these seem too long to write every time I have also added some Aliases

BIOS:

```Rust
cargo bb / cargo bbr
```

UEFI:

```
cargo bu / cargo bur
```

Then the resulting .img files will be located in `target/`

The only difference is that UEFI uses conditional compilation using feature flags
 
```Rust
#[cfg(feature = "UEFI")]
// UEFI code

#[cfg(not(feature = "UEFI"))]
// Non UEFI code

```

This is not used for anything important yet

