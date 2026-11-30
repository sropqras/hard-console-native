# hard-console-native

Prebuilt native engines that the Hard Console Android app downloads on first use.
This repository holds release files only; nothing here is built by hand.

## DiT image engine (`dit-engine-*` releases)

- Source: [happyyzy/stable-diffusion.cpp](https://github.com/happyyzy/stable-diffusion.cpp),
  branch `work/qualcomm-hexagon-optimizations` (MIT, see `LICENSE-stable-diffusion.cpp`),
  with the ggml submodule of that commit. The release notes name the exact commit.
- Contents (Android arm64):
  - `libsdserver.so`: stable-diffusion.cpp's HTTP server built as a shared library
    (entry point `hard_sd_main`), with the Hexagon NPU and Adreno OpenCL backends;
  - `libggml-htp-v73/v75/v79/v81.so`: the Hexagon DSP skeletons for each NPU generation;
  - `sd-launch`: the small launcher the app ships in its APK, which loads `libsdserver.so`;
  - `SHA256SUMS`.
- Built in CI with the Android NDK and the Qualcomm Hexagon SDK
  (`ghcr.io/snapdragon-toolchain/arm64-android`); the app pins each file by SHA-256.

Model weights are not included; the app downloads them from their own Hugging Face
repositories under their own licences.
