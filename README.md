# Zenon Argon2 FFI library

Minimal implementation of the Argon2 library in C++ for Alphanet - Network of Momentum Phase 0.

## Build from source

```bash
git clone https://github.com/zenon-network/argon2_ffi.git
cd argon2_ffi
cmake CMakeLists.txt
make
```

The generated library can be found in the `./build/` folder.

## Releases & Behavior Notes

- **Manual / tag-driven releases:** Pushes to `master` build and verify artifacts in CI but no longer auto-publish GitHub Releases. Publish a release by pushing a semantic version tag (`v*`, e.g. `v0.1.0`) or triggering `workflow_dispatch` on `master` with an explicit `release_tag` input.
- **Prerelease vs. `latest`:** Hyphenated tags (for example `v0.1.0-rc.1`) are automatically published with `prerelease: true` and `make_latest: false`. Consumers that fetch `latest: true` releases (such as `znn_sdk_dart`'s library updater) require a non-prerelease tag (for example `v0.1.0`).
- **Error handling in `hp_argon2_hash`:** On any Argon2 error or unknown Argon2 type, `hp_argon2_hash` securely wipes (`secure_wipe_memory`) and frees the raw hash buffer and returns `NULL` instead of base64-encoding uninitialized memory.

## Contributing

Please check CONTRIBUTING for more details.

## License

The MIT License (MIT). Please check LICENSE for more information.
