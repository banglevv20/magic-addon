# Magic Addon

**A modular extension format for Android, designed for non-root devices with Root support.**

Magic Addon enables developers to package shell scripts, device customizations, and interactive WebUI interfaces into reusable ZIP modules.

Originally developed for [Magic Tuner](https://github.com/banglevv20/magic-tuner), Magic Addon is being documented as a public module specification that other Android applications can implement independently.

## Purpose

- Establish a consistent module format for Android customization.
- Support non-root execution through Shizuku and execution with Root access.
- Make modules portable between compatible host applications.
- Provide a simple lifecycle for installation, activation, customization, and removal.
- Enable interactive module interfaces without requiring a separate Android application for each module.

## How It Works

Magic Addon defines the package format and module behavior. A compatible host application manages the module, provides the execution environment, and exposes supported WebUI APIs.

| Component | Responsibility |
| --- | --- |
| Magic Addon | Module format, metadata, lifecycle, and WebUI conventions |
| Host application | Module management, execution, permissions, and WebUI integration |
| Shizuku / Root | Authorized execution environment |

Magic Addon does not grant Root access or bypass Android security restrictions. Commands are limited by the permissions available in the selected execution environment.

## Official Template

Download [Magic Addon Template v4.0.0](https://github.com/banglevv20/magic-addon/releases/tag/template-v4.0.0) or get the [ZIP package](https://github.com/banglevv20/magic-addon/releases/download/template-v4.0.0/Magic.Addon.v4.0.0.zip).

## Module Structure

The official template uses the following structure:

```text
MagicAddon.zip
├── info.sh
├── install.sh
├── icon.png
├── customize/
│   ├── database.sh
│   └── props.sh
├── uninstall/
│   └── uninstall.sh
└── webroot/
    ├── index.html
    ├── style.css
    ├── mt-bridge.js
    ├── test.js
    ├── actions/
    │   └── diagnostic.sh
    └── assets/
```

The files must be placed directly in the ZIP root, not inside an additional parent folder.

| File or directory | Requirement | Purpose |
| --- | --- | --- |
| `info.sh` | Required | Module identity and metadata |
| `install.sh` | Required | Installation routine |
| `icon.png` | Optional | Custom module icon |
| `customize/` | Optional | Silent customization scripts |
| `uninstall/uninstall.sh` | Optional | Revert changes and clean up |
| `webroot/` | Optional | Interactive WebUI; requires `index.html` when provided |

### Module Metadata

`info.sh` is a key-value metadata descriptor, not an executable installation script.

```text
ID=example-addon
name=Example Addon
version=1.0.0
versionCode=1
author=Developer Name
description=A sample Magic Addon module.
updateUrl=https://raw.githubusercontent.com/username/repo/main/version.json
magicver=5232
```

Use a unique, stable module ID. Increase `versionCode` when publishing a new module version. The optional `updateUrl` points to update metadata containing a numeric `versionCode`.

The current implementation uses `magicver` as a required Magic Addon package marker. It is not yet a formal specification version.

## Module Lifecycle

| Operation | Behavior |
| --- | --- |
| Install / Reinstall | Run the installation routine and apply customization scripts after successful installation. |
| Enable | Reapply eligible customization scripts. |
| Refresh | Re-read the stored module status without executing scripts. |
| Disable | Run the cleanup routine, if provided, and stop automatic customization. |
| Uninstall | Run the cleanup routine, if provided, and remove the module. |
| Automatic execution | In Magic Tuner, enabled modules are reapplied when the host is opened with the required access, normally once per device boot after successful execution. |

Customization scripts are intended to run silently and should be safe to execute repeatedly. Developers should provide an appropriate cleanup routine for changes that must be reverted. Use `database.sh` for Android settings and `props.sh` for properties supported by the execution environment.

## WebUI

Magic Addon supports optional local interfaces built with HTML, CSS, and JavaScript. The entry point is `webroot/index.html`.

The Magic Tuner implementation provides:

- Local WebUI assets and script execution.
- Compatibility with selected KernelSU and APatch WebUI APIs, including `exec`, `spawn`, `moduleInfo`, and `toast`.
- A native Magic Tuner bridge for named local script actions.
- A WebUI compatibility test for supported APIs.

Remote WebUI resources and external navigation are restricted in the current implementation. API compatibility does not imply that a command requiring Root will work on a non-root device.

## Supported Host Applications

| Application | Status |
| --- | --- |
| [Magic Tuner](https://play.google.com/store/apps/details?id=com.levv.gametuner) | Current reference implementation |

Other developers are invited to follow the package format, lifecycle rules, and WebUI conventions as the specification is finalized. Host applications should explicitly document supported access modes and API capabilities.

## Security

Modules execute scripts with the access granted to their host application. Install modules only from trusted developers, validate packages before execution, and respect Android permission boundaries.

Avoid assuming that a command will work on every device. Test installations, repeated execution, and cleanup in each access mode you claim to support.

## Project Status

The public Magic Addon specification is in development. This README introduces the current format implemented in Magic Tuner. Read the [Magic Addon Specification v1.0 (Draft)](SPECIFICATION.md) for the current technical requirements. Detailed WebUI API documentation, specification versioning, and official template distribution will be maintained in this repository.

Magic Addon is a separate module format. It is not a Root provider and does not require Magisk module compatibility.

## Credits

- **Magic Addon Creator & Maintainer** — [Levv](https://www.youtube.com/c/BANGLEvV)
- **Core Contributor** — [User Sabun](https://www.youtube.com/channel/UCHepqylvjYSUcoxwu75uCmg/join)
- **Android Platform Documentation** — [Android Developers](https://developer.android.com)
- **Root Environment Reference** — [Magisk (topjohnwu)](https://github.com/topjohnwu/Magisk)
- **Shizuku Service** — [RikkaApps](https://shizuku.rikka.app/)
- **WebUI API Reference** — [KernelSU](https://github.com/tiann/KernelSU)
- **WebUI Compatibility Reference** — [APatch](https://github.com/bmax121/APatch)

## License

Licensing for the Magic Addon specification and official template is pending. Magic Tuner remains proprietary software; its application source code is not included in this repository.
