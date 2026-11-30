# FurrVI HIGH for Windows 10

The **HIGH** (visuals) build of [FurrVI](https://github.com/furrVIco) for **Windows 10**. It needs an **NVIDIA RTX** GPU.

The HIGH host needs mesh shaders at **Shader Model 6.6**. Windows 11's own Direct3D 12 has that; Windows 10's doesn't. This build is the same as [FurrVI HIGH](https://github.com/furrVIco/furrVI-high), with two differences:

- **`bin\furrvi-high.exe`:** the same host built with the D3D12 Agility SDK exports (`D3D12SDKVersion` 620, `D3D12SDKPath` `.\D3D12\`).
- **`bin\D3D12\D3D12Core.dll`:** Microsoft's D3D12 Agility SDK 1.620.2 runtime, which gives Windows 10 Shader Model 6.6. Microsoft lets apps redistribute it; its licence is in `LICENSES`.

## Install

Use the **Windows 10 edition of the FurrVI launcher**, `FurrVI-Win10_<version>_x64-setup.exe` from the [launcher releases](https://github.com/furrVIco/furrVI-launcher/releases/latest):

1. Pick **HIGH**.
2. Click **Download**.
3. Click **Play**.

It downloads and updates this build. You can also install `FurrVI-HIGH-Win10-<version>-setup.exe` from this repository's releases.

On **Windows 11**, use the normal launcher and [FurrVI HIGH](https://github.com/furrVIco/furrVI-high) instead.

You need your own copy of the game: no game files are included. Your saves and settings live in `%LOCALAPPDATA%\FurrVI\high`.

## Licence

The host and `viper.exe` are GPL-3.0-or-later; see `LICENSE` and each build's `LICENSES` and `SOURCE.txt`. Each release has a `-source.zip` with the complete source it was built from.
