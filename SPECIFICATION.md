# Magic Addon Specification

**Current format:** Magic Addon Template v4.0.0, as implemented by Magic Tuner (December 2026).

This document describes the current Magic Addon package format and lifecycle as a reference for interoperable implementations. It is intended for module authors and developers of compatible Android host applications.

The words **MUST**, **SHOULD**, and **MAY** identify mandatory, recommended, and optional behavior for compatible implementations, respectively. Reference-host implementation details are labeled separately. This document records the current format without introducing new runtime requirements or metadata fields into existing modules. Independent host implementations still require compatibility testing.

## 1. Scope

A Magic Addon is a ZIP package containing Android shell scripts, module metadata, and optionally a local WebUI. Its purpose is modular script execution through an authorized host, particularly on non-root devices.

The format is independent of the host's application identity, UI design, storage location, and programming language. It does not define a Root provider, a boot-time filesystem overlay, or a mechanism for bypassing Android permissions.

## 2. Access and execution environment

- A host MUST obtain valid authorization before executing a module script or WebUI command.
- Non-root support uses an authorized shell execution environment, such as Shizuku started through ADB.
- Hosts MAY also support Root access. They MUST accurately report the access available to the module.
- Modules MUST respect the available permissions and MUST NOT assume that Root-only commands are supported in non-root mode.
- Modules SHOULD detect unsupported operations and return appropriate errors. Commands, properties, and settings can vary between Android versions and devices.
- Hosts SHOULD perform execution and permission checks asynchronously, keeping the user interface responsive.

A package does not obtain new permissions simply by being installed. Compatibility must be verified for each supported execution environment.

## 3. ZIP package

### 3.1 Required layout

```text
MagicAddon.zip
├── info.sh
├── install.sh
├── icon.png                     (optional)
├── customize/                   (optional)
│   ├── database.sh
│   └── props.sh
├── uninstall/                   (optional)
│   └── uninstall.sh
└── webroot/                     (optional)
    ├── index.html
    └── ...
```

The archive MUST contain one root-level `info.sh` and one root-level `install.sh`. Required paths are case-sensitive. Do not include an enclosing directory around the package contents.

Additional assets and files MAY be included. A host MUST NOT execute arbitrary files simply because they are present in the archive.

Archives MUST NOT contain paths that escape the extraction directory, conflicting or duplicate destination paths, or symbolic links used to access files outside the package. Host implementers SHOULD reject ambiguous archive paths and enforce bounded extraction.

Host-owned state such as the disabled marker and installation transaction state MUST NOT be supplied or modified by the module to override the host's lifecycle.

### 3.2 Reference-host resource limits

The following limits describe the current Magic Tuner implementation. Other compatible hosts should document their own limits and reject oversized packages safely.

| Resource | Limit |
| --- | ---: |
| ZIP file | 256 MiB |
| ZIP entries, including directory entries | 1,024 |
| Single extracted file | 64 MiB |
| Total extracted size | 256 MiB |
| Metadata file | 64 KiB |
| WebUI files | 256 |
| Single WebUI asset | 4 MiB |
| Total WebUI assets | 8 MiB |

These are host safety limits, not required target sizes for modules. Keep packages substantially smaller whenever possible.

## 4. Metadata

The file `info.sh` MUST be treated as UTF-8 key-value text, not evaluated as a shell script.

- Use one `key=value` pair per line.
- The first equals sign separates the key from its value.
- Leading and trailing whitespace is ignored.
- Blank lines and lines beginning with `#` are ignored.
- Values may contain spaces. Do not wrap values in shell quotes; those quotes would become part of the value.
- Do not duplicate keys. Unrecognized keys SHOULD be ignored.

### 4.1 Fields

| Key | Requirement | Meaning |
| --- | --- | --- |
| `ID` | Required | Stable, unique module identifier |
| `magicver` | Required | Non-empty Magic Addon package marker |
| `name` | Recommended | Human-readable module name |
| `version` | Recommended | Human-readable module version |
| `versionCode` | Recommended | Non-negative integer used for update comparison |
| `author` | Recommended | Developer or author |
| `description` | Recommended | Short description of the module |
| `updateUrl` | Optional | HTTPS URL to module update metadata |

Use exactly the key spellings shown for portable packages. The ID MUST NOT be empty, a path, or contain path separators, NUL characters, or consecutive dots. Authors SHOULD use lower-case ASCII letters, digits, hyphens, and underscores for new IDs.

Once distributed, an ID SHOULD remain unchanged across all versions of the same module. Reusing an ID identifies a replacement of the same module, not an independent module.

### 4.2 Example

```text
ID=example-addon
name=Example Addon
version=1.0.0
versionCode=1
author=Developer Name
description=An example module for Android customization.
magicver=5232
```

The official template currently uses `magicver=5232`. Magic Tuner checks for the presence of this marker but does not negotiate a specification version from its numeric value. Do not interpret this value as a minimum Android SDK, module version, or formal specification version.

## 5. Shell scripts

### 5.1 Execution conventions

Lifecycle scripts MUST be compatible with Android's system shell. A recommended shebang is `#!/system/bin/sh`. Do not assume Bash extensions or additional executables are available.

Scripts MUST NOT depend on a specific host application package name, permanent installation directory, or inherited working directory. In the reference host, installation may take place in a temporary staging directory before the package is activated.

Return exit status `0` on successful execution and a non-zero status on failure. Authors SHOULD use ordinary failure codes from 1 to 125. In particular, avoid exit status 255 because the current Magic Tuner Shizuku execution path tolerates it as a legacy compatibility behavior.

Critical command failures must be propagated through the final script exit status. Suppressing output must not conceal failed operations.

### 5.2 Installation

`install.sh` runs when the module is installed or reinstalled.

- Perform one-time installation operations here.
- Installation messages MAY be displayed by the host.
- Do not invoke `customize/` manually; the host runs customization after a successful installation routine.
- Do not assume a permanent module path during installation.

The host SHOULD stage and validate the new package before replacing an installed package and attempt recovery if installation or post-install customization fails.

A reinstall with the same ID replaces the existing package. In the current Magic Tuner implementation, a successful reinstall activates the new package, including when the previous package was disabled. Reinstall is not a promise to run the old version's cleanup first; module authors should account for changes between versions.

### 5.3 Customization

The `customize/` directory contains repeatable, silent scripts used to apply module behavior.

- `database.sh`: Android settings operations.
- `props.sh`: Android system property operations supported by the available access.

The reference host executes top-level shell scripts in this directory in the following order, when present:

1. `global.sh` (legacy)
2. `system.sh` (legacy)
3. `secure.sh` (legacy)
4. `database.sh`
5. `props.sh`
6. Other top-level `.sh` files, sorted by name without regard to case.

For new modules use `database.sh` and `props.sh` instead of the three legacy settings scripts. Do not expect nested scripts to execute automatically.

Customization MUST be repeatable without accumulating unwanted changes. Keep scripts silent and avoid artificial delays. It is the module author's responsibility to ensure cleanup can reverse its changes.

### 5.4 Cleanup

The optional `uninstall/uninstall.sh` is the cleanup entry point. It is used when disabling and normally when removing a module, including a previously disabled module.

- Reverse settings, properties, files, or other changes owned by the module.
- Preserve unrelated user settings and changes made by other modules.
- Make cleanup safe to repeat, even if installation was incomplete or cleanup ran before.
- Run silently and propagate relevant failures.

The template includes a local cleanup wrapper and a `__CLEANUP__` delimiter. This is a template implementation detail, not a mandatory host-parsed marker. Developers MAY use an ordinary compatible shell script at the cleanup path.

## 6. Module lifecycle

| Operation | Expected behavior |
| --- | --- |
| Install | Validate and extract, execute `install.sh`, then apply customization and register the installed module. |
| Reinstall | Install a replacement package with the same ID; restore the prior installed package on a failed replacement where possible. |
| Enable | Run customization, then record the enabled state if successful. |
| Disable | Run cleanup if present, then record the disabled state if successful. |
| Refresh status | Re-read stored module state without executing installation or customization scripts. |
| Uninstall | Run cleanup if present and remove the installed package. |
| Force remove | Optional recovery action after explicit user authorization when normal cleanup cannot complete. |

The host MUST skip disabled modules during automatic customization. It SHOULD persist module state and serialize conflicting operations.

A failed toggle SHOULD preserve or restore the prior enabled/disabled state where possible. A normal uninstall failure SHOULD retain the package so cleanup can be retried. Force removal does not guarantee that device-level changes have been reversed.

A successful package rollback is not a guarantee of full system rollback; script side effects require appropriate cleanup.

### 6.1 Automatic execution

In the reference host, automatic customization runs when the application is opened and Root or Shizuku access is available. A successful pass is normally recorded once per device boot. If boot-count information is unavailable, the host falls back to tracking completion in its current process.

Incomplete passes can be retried, so modules MUST NOT depend on exactly one execution. A disabled module is not automatically executed.

This is host-triggered reapplication, not a promise that scripts run immediately at boot or continuously in the background.

## 7. Update metadata

A module MAY expose an HTTPS JSON document through `updateUrl`.

Example:

```json
{
  "versionCode": 2
}
```

Compare the remote numeric `versionCode` with the installed module's version code:

- A greater remote value indicates an available update.
- An equal or lower value indicates no newer update.
- An absent, invalid, placeholder, or unreachable URL has no verified update status.

The current Magic Tuner implementation checks update availability; this metadata is not a mandatory automatic download or installation API.

## 8. Module appearance

A root-level `icon.png` MAY provide a custom icon. Hosts MAY support additional visual assets. The reference host accepts root-level PNG, JPG, JPEG, or WebP images other than the icon as custom background candidates, choosing the largest candidate by file size. This presentation behavior is not part of the required execution contract.

## 9. WebUI

WebUI is an optional capability. A module that provides WebUI MUST include `webroot/index.html` as its entry point. HTML, CSS, JavaScript, images, and related resources are stored locally within `webroot/`.

The reference implementation supports two API surfaces:

- Selected KernelSU/APatch-style asynchronous APIs through `ksu`: `exec`, `spawn`, `moduleInfo`, `toast`, `fullScreen`, `enableEdgeToEdge`, and `exit`.
- The Magic Tuner named-action API, accessed through the template's `MagicTuner.runAction(name)` helper. Named scripts are stored at `webroot/actions/<name>.sh`.

These API surfaces are separate. Support for named-action execution does not imply support for arbitrary shell commands, and compatibility with selected APIs does not imply full KernelSU or APatch module compatibility.

WebUI hosts MUST restrict privileged bridges to trusted local module content. Access MUST be bounded by the user's existing authorization. Hosts SHOULD reject external navigation and unauthorized resources, validate local content before opening it, limit request size and execution time, and return explicit errors when an API is unavailable or an operation fails.

Detailed signatures and example requests will be documented in a separate WebUI specification. Modules SHOULD check for API availability rather than assuming every host supports every function.

## 10. Compatibility checklist

Module authors should test the following on every execution environment they advertise:

- ZIP validation and metadata parsing.
- Installation, including detection of script failures.
- Modification or replacement followed by reinstall.
- Replacement when package files are added or removed.
- Enable, disable, and repeated cleanup.
- Automatic customization with a disabled module present.
- Recovery from interrupted installation and missing authorization.
- Normal uninstall without changes left behind.
- WebUI entry point, supported APIs, and command error handling, if WebUI is included.

The host SHOULD report which capabilities are supported, and must not present a device operation as successful when it has failed. These are interoperability test targets, not a claim that every module has passed them.

## 11. Specification evolution

This specification follows the currently distributed Magic Addon Template v4.0.0. There is no independent specification-version field in the module format. The module's `version` and `versionCode` describe the module release, while `magicver` remains the existing package marker.

Future specification changes should preserve backward compatibility wherever possible and document changes in behavior or requirements. No new mandatory metadata field is introduced by this specification.

Magic Tuner is the current reference implementation. The specification and official template license are pending; see [README.md](README.md) for project status and attribution.
