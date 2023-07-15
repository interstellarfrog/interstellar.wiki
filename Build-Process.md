# Build Process

The build process is currently really easy its as simple as running

BIOS:

```Rust
cargo build / cargo build --release
```

UEFI:

```
cargo build --features interstellar_os/UEFI / cargo build --release --features interstellar_os/UEFI
```

If these seem to long to write every time I have also added some Aliases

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

Currently the conditional compilation is only used to switch ASLR on for UEFI and off for BIOS

