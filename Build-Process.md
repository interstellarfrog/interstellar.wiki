1. interstellar_os is built using the x86_64-unknown-none target to produce a binary that does not rely on any libraries or underlying OS.
2. The build script of interstellar then fetches the binary location and fetches all of the files out of initrd-files and converts them to a flat file system format and uses the bootloader crate to build the resulting image files.
3. The image files are moved to the target directory for easier access.

Building is currently really easy its as simple as running

BIOS:

```Rust
cargo bb / cargo bbr
```

UEFI:

```
cargo bu / cargo bur
```

Then the resulting .img files will be located in `target/`
 
