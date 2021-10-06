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