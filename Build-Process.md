# Build Process

The build process is currently really easy its as simple as running

BIOS:

```Rust
cargo build
```

UEFI:

```
cargo build --features interstellar_os/UEFI
```

Then the resulting .img files will be located in `target/`

The only difference is that UEFI uses conditional compilation using feature flags
 
```Rust
#[cfg(feature = "UEFI")]
// UEFI code

#[cfg(not(feature = "UEFI"))]
// Non UEFI code

```


