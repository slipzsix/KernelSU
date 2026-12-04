**English** | [Español](README_ES.md) | [简体中文](README_CN.md) | [繁體中文](README_TW.md) | [日本語](README_JP.md) | [한국어](README_KR.md) | [Polski](README_PL.md) | [Português (Brasil)](README_PT-BR.md) | [Türkçe](README_TR.md) | [Русский](README_RU.md) | [Tiếng Việt](README_VI.md) | [Indonesia](README_ID.md) | [עברית](README_IW.md) | [हिंदी](README_IN.md) | [Italiano](README_IT.md)

# [KernelSU](https://github.com/backslashxx/KernelSU)

<img src="https://kernelsu.org/logo.png" style="width: 96px;" alt="logo">

A kernel-based root solution for Android, based on [Backslashxx/KernelSU](https://github.com/backslashxx/KernelSU), with a legacy non-GKI driver for `arm64` devices running a 4.14+ non-GKI kernel.

This project supports only four managers:

- KernelSU (official)
- KernelSU-Next (normal)
- KernelSU-Next (spoof)
- FinaSU
- BakaSU

Note: "KernelSU-Next (spoof)" is not a fifth manager — it is the spoofed
package of KernelSU-Next, so the total is still four.

## Hook support

Choose one hook method together with `CONFIG_KSU=y`:

- `CONFIG_KSU=y` + `CONFIG_KSU_TAMPER_SYSCALL_TABLE=y`, or
- `CONFIG_KSU=y` + `CONFIG_KSU_HACK_ARM64_BRANCH_LINK=y`

Add `CONFIG_KSU_SUSFS=y` if needed.

## Install

```sh
curl -LSs "https://raw.githubusercontent.com/slipzsix/KernelSU/master/kernel/setup.sh" | bash -s master
```

Always pass `master`. Without an argument, `setup.sh` checks out the latest
git tag instead.

## License

Files under `kernel` and `uapi` are [GPL-2.0-only](https://www.gnu.org/licenses/old-licenses/gpl-2.0.en.html);
all other parts are [GPL-3.0-or-later](https://www.gnu.org/licenses/gpl-3.0.html).
