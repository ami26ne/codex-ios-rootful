# Codex CLI for rootful iOS

Build OpenAI Codex CLI 0.173.0 as an `iphoneos-arm` Debian package for a rootful jailbreak. The payload is native arm64 and targets iOS 15.0 or later. The intended test device is an iPhone 7 Plus on iOS 15.8.7.

**Status:** experimental port. The packaging checks pass locally. A successful build and an on-device test of 0.173.0 are still needed. See the [build history](../../actions/workflows/release.yml).

## Build

On macOS with Xcode and the iPhoneOS SDK, install Rust through rustup and the packaging tools with `brew install ldid dpkg`. Run:

```sh
make check
make PACKAGE_FLAVOR=rootful deb
```

The package appears in `build/Packages/`. In a GitHub fork you can also enable Actions and manually run **iPhone 7 rootful**. Successful runs provide a package and SHA256SUMS in the **codex-debs** artifact.

## Install and check

Use a rootful device reporting `iphoneos-arm` from `dpkg --print-architecture`. Extract the build artifact on the Mac and check it with `shasum -a 256 -c SHA256SUMS`. With an existing SSH-over-USB tunnel on local port 2222:

```sh
scp -P 2222 wiki.qaq.codex_0.173.0_iphoneos-arm.deb root@localhost:/tmp/codex-rootful.deb
ssh -p 2222 root@localhost
dpkg -i /tmp/codex-rootful.deb
codex --version
codex mcp list
```

The launcher installs in `/usr/bin` and starts the CLI in `/usr/libexec/codex`. MCP servers are configured separately. For bug reports, include your iOS version, package architecture and the exact error. Remove tokens and private device information before posting.

## Credits and license

Based on [OwnGoal Studio’s iOS packaging](https://github.com/owngoal-dev/codex) and [OpenAI Codex](https://github.com/openai/codex). This is an independent community port. Packaging is distributed under the [MIT license](LICENSE). Upstream Codex is Apache-2.0.
