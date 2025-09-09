This page is for Unicorn developers only.

## Building fuzzing targets

```bash
cmake .. -DUNICORN_FUZZ=1
```

## Generating headers for softmmu

This is equivalent to `make headers` in Unicorn1.

```bash
sh symbols.sh
```

## BE Ports

- Register size must be exactly matched.
- `uc_mem_write/read` needs to care about endianness while `uc_reg_read/write` does not.

## Release steps

- Sync docs&&changelog from Github wiki.
- Bump version in `unicorn.h`, `CMakeLists.txt`, `setup.py`, `Cargo.toml`, `UnicornEngine.fsproj`, `UnicornSamples.csproj`, `version.rb`
- Update bindings by `make` in `bindings` directory
- Tag `vx.y.z` && push.
- Tag `x.y.z` && release!