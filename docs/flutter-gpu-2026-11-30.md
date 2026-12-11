# GSMLG GPU Profile on JingPad

[Home](../README.md) · [Application development](development.md)

## Scope and current behavior

The existing **GSMLG** home screen entry now selects a device-specific native
Wayland GPU profile. The actual renderer is **PowerVR Rogue GM9446**, using
OpenGL ES 3.2, vendor driver `1.11@5516664`, and Flutter Impeller. Application
layout uses the accepted 2× scale. GPU selection applies to this application;
it does not enable acceleration for every installed Flatpak.

The original `org.gsmlg.app` Flatpak remains installed as the software-rendering
fallback and supplies the portal identity used by the GPU launcher. Running
`flatpak run --user org.gsmlg.app` still selects that original software profile.
Do not uninstall it while using the GPU profile.

## Build and input integration

The application starts from GSMLG revision
`d5120c82c6bd956ea630941a4f686cab3d7954cf`, Flutter 3.47.7, and Dart 3.13.5.
The device entry supplies 2× layout, touch coordinates, and keyboard metrics.
The Flutter engine, Chinese font bytes, default font alias, existing font
families, and font license are preserved.

Toolbox Editor initially connected an input client without requesting keyboard
display. The published fix is tracked in
[duskmoon-flutter issue #28](https://github.com/duskmoon-dev/duskmoon-flutter/issues/28).
The rebuilt application updates only `duskmoon_code_engine` and its required
`duskmoon_highlight` dependency from 2.2.3 to 2.2.4. Other locked dependencies
remain unchanged. Only `pubspec.yaml` and `pubspec.lock` changed among the
2,699 original source files; no editor implementation was patched locally.

Five widget checks passed, covering scale/geometry, Linux keyboard activation,
text/deletion, dismissal/retap, and read-only behavior. Analysis and formatting
passed. The ARM64 release was built on DGX Spark with CPUs 0–1, nice level 10,
a two-CPU quota, and an 8 GiB memory limit. Its archive SHA256 is
`afc7d6c4642ca74b1b4342b3f5185a486b2527e12337970b53e3db3a29a5ec33`.

## Runtime and storage

Persistent assets and launcher sources are retained on the tablet under:

```text
/home/gao/.local/share/jingpad-gpu/gsmlg-v2/
```

`production_launcher.py`, `production_mount.py`, and `production_inner.py`
create an explicit filesystem view with a compatible runtime, a private EGL
adapter, the pinned Wayland buffer-resize bridge, and required vendor graphics
files/devices. The kernel, compositor, and installed graphics libraries were
not replaced. Runtime and application files retained through hardlinks must
not be edited in place.

This compatibility profile retains host UID ownership for Android properties
and a private PID namespace. Application code runs as UID/GID 1000 with zero
effective/permitted capabilities and `NoNewPrivs=1`. Host SSH files, other app
data, maintenance directories, and shadow are hidden. This is a custom
host-UID profile, not the ordinary Flatpak user namespace.

A fixed Python holder started through the original Flatpak performs file
forwarding and keeps its **real filtered D-Bus proxy** alive. Reusing that
proxy preserves portal identity required by the image loader. A replacement
host-side proxy failed full-app startup; disabling the image sandbox was not
used. Fixed document forwarding, scoped writes, native library loading, DNS,
and certificate-verified HTTPS passed preflight.

The production profile mounts the original
`~/.var/app/org.gsmlg.app/` and preserves its data/config/cache/state paths.
A consistent backup of 231 files was verified before opening production data.
The private backup, SHA256 manifest, and launch checks are under:

```text
/home/gao/jingos-maintenance/20261129T082909Z-gpu-prototype-_zabe8c4/production-v1/
```

## Desktop entry and rollback

The canonical `/usr/share/applications/org.gsmlg.app.desktop` points to the
persistent GPU desktop file. Its filename, name, icon, and grid position are
preserved. A same-name user entry overrides the original Flatpak export, which
otherwise wins desktop-cache lookup even after switching the system entry.
Creating and then removing that user entry made JingOS remove the icon and
compact the grid during a rollback trial. The exact original layout was
recovered and verified against its saved hash. The final procedure keeps both
entries in GPU and software modes, changing their targets without removing
the launcher identity. Enable → rollback → enable passed with the original
layout unchanged at every step. The custom desktop file is mode `0755`;
KLauncher's user-entry trust check requires it to be executable.

Run as `gao` on the tablet, after closing GSMLG normally:

```bash
# Restore the original software launcher; keep all current application data.
python3 ~/.local/share/jingpad-gpu/gsmlg-v2/switch_production_launcher.py rollback
flatpak run --user org.gsmlg.app
```

To select GPU again, close the software instance, then run:

```bash
python3 ~/.local/share/jingpad-gpu/gsmlg-v2/switch_production_launcher.py enable
python3 ~/.local/share/jingpad-gpu/gsmlg-v2/production_launcher.py
```

The switch helper verifies the saved launcher state, changes matching links,
and rebuilds the KDE cache in the desktop session. It does not restore or
delete app data. The launcher checks pinned assets and original Flatpak commit
`34e5d12bf19f059e62ffa1625ea9e5813dbb830d4bd96de719bfa9dc3db78f2b`.
Review and revalidate the profile before updating that Flatpak or its assets.

## Acceptance and remaining checks

The user confirmed smooth GPU rendering, accurate touch, ordinary keyboard
input/Backspace, and the repaired Editor keyboard behavior in the GPU candidate.
The restricted production profile also started with the PowerVR context,
Maliit, resize bridge, and original data mount/XDG paths verified. A subsequent
`KLauncher.start_service_by_desktop_name` call for `org.gsmlg.app` started that
same real-data GPU profile through the canonical desktop identity. Physical
home screen tapping with this final entry remains a separate acceptance check.
Application stdout/stderr were discarded; no application input, screenshots,
or desktop pixels were collected.

Chinese character display and Chinese input are separate: the font profile
is preserved, while Chinese keyboard switching/candidate UI remains unresolved.
The existing Secret Service had no owner, so credential-service functionality
has not been established. Individual plugin functions, full reboot persistence,
and suspend/resume still require separate tests.
