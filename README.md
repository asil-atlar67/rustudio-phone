# rustudio for phones

An unofficial build of the [rustudio](https://github.com/rustudio-org/rustudio) player for ARM64 Linux on a phone, with a small patch:

- `--no-render` no longer works out lighting, part draws and terrain meshes that nobody sees (`RUSTUDIO_NO_RENDER_FULL=1` turns that back on)
- `RUSTUDIO_NO_RENDER_GUI=N`: with `--no-render` the GUI is laid out every Nth frame
- `RUSTUDIO_TEXTURE_MAX_DIM=N`: a size limit for textures, for GPUs that share the RAM

The workflow in `.github/workflows/build.yml` holds the patch and the exact source commit. Finished builds and `phone.patch` are under Releases.
rustudio and this patch are licensed under the GPL-3.0. Not affiliated with rustudio or Roblox.
