# Third-Party Notices

VOIDWORM original source code and original project assets are Copyright © 2026 lewonn / LWNX DSP and are licensed under the GNU Affero General Public License, version 3.0 (`AGPL-3.0-only`).

The VOIDWORM licence does not replace or modify the licences of third-party components. Each third-party component remains subject to its own copyright notices and licence terms.

## JUCE

VOIDWORM uses JUCE 8.0.17-security as a Git submodule:

- Repository: <https://github.com/juce-framework/JUCE>
- Pinned commit: `dabd5ad13cd869cba41046947fffc8e5ce5cd662`
- Path: `vendor/JUCE`
- Licence information: <https://github.com/juce-framework/JUCE/blob/8.0.17-security/LICENSE.md>

JUCE Framework modules are offered by their copyright holder under the GNU Affero General Public License v3 and a separate commercial JUCE licence. VOIDWORM uses the AGPLv3 option. JUCE is not relicensed by VOIDWORM or LWNX DSP.

JUCE contains or integrates additional third-party components under their own terms, including Apache-2.0, BSD, ISC, MIT, zlib, public-domain, and other component-specific licences. Their authoritative notices are retained in the pinned JUCE submodule.

Clone the repository with `--recurse-submodules`, or run `git submodule update --init --recursive`, to obtain the pinned JUCE source and its complete notices.

## Steinberg ASIO SDK

The Windows Standalone lists ASIO audio devices through three headers from Steinberg's ASIO SDK 2.3.4:

- Source: <https://download.steinberg.net/sdk_downloads/ASIO-SDK_2.3.4_2025-10-15.zip>
- SHA-256 of that archive: `d5ebf0c20dd2c5f43771fd0c1418f4b361bf52434ee670097cfa6b3a335e2eca`
- Files: `asio.h`, `asiosys.h`, `iasiodrv.h`, unmodified
- Path: `vendor/asiosdk`

Steinberg offers the ASIO SDK under its proprietary ASIO licence or, alternatively, the GNU General Public License version 3. VOIDWORM uses the GPLv3 option, which is compatible with VOIDWORM's AGPL-3.0 under section 13 of both licences. The SDK's own licence statement is kept as `vendor/asiosdk/LICENSE.txt` and the GPLv3 text as `vendor/asiosdk/GPL-3.0.txt`. The SDK is © Steinberg Media Technologies GmbH and is not relicensed by VOIDWORM or LWNX DSP.

ASIO is a trademark and software of Steinberg Media Technologies GmbH.

## Build and platform components

VOIDWORM's build may use SDKs, compiler runtime libraries, system libraries, and packaging tools supplied separately by their respective vendors. Those components are not relicensed by VOIDWORM and are not included in the AGPL grant except where their own licences expressly provide otherwise.
