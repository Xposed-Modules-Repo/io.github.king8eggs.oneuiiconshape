# OneUI Icon Shape

An LSPosed module (libxposed API 101) that forces a uniform icon shape on Samsung One UI Home — including legacy / non-adaptive icons that Samsung's icon tray normally leaves in the default squircle — plus the Settings app list and notification shade icons.

Developed and tested **only on the author's own phone and setup**: Galaxy S26 Ultra, Android 17, One UI Home 18.0.07.53 (`com.sec.android.app.launcher`), KernelSU + LSPosed. It has not been tested on any other model, One UI version, or root setup. On other devices it may work, partially work, or not work at all.

## Features

- 15 icon shapes: diagonal cut, circle, rounded square, square, squircle, hexagon, octagon, diamond, pentagon, teardrop, leaf, arch, shield, heart, star
- Per-shape adjustments (each shape remembers its own): scale, rotation, corner smoothing, diagonal cut overlay, with reset
- Applies to home screen, app drawer, dock, folder icons, Settings app list, and notification shade icons
- Per-app custom icons (including system apps), applied by exact package name, with direct overlay; shape applies to custom icons after tapping Save settings
- Restore default icon per app while keeping the selected shape
- Icon DB tools: clear/regenerate, direct rewrite, restore (root)

## Requirements

- Rooted Samsung device with LSPosed supporting libxposed API 101
- Scope: One UI Home (`com.sec.android.app.launcher`), Settings (`com.android.settings`), SystemUI (`com.android.systemui`)
- Root access for the module app (applying shape changes clears the launcher icon cache)

## How is this different from Good Lock Theme Park?

Theme Park is Samsung's official, no-root theming tool: it applies icon theme packs, colors and effects across the device. This module instead hooks One UI Home's icon pipeline directly (root + LSPosed), forcing one chosen shape onto every icon — including legacy icons Theme Park leaves untouched — and also covers Settings and notification shade icons, per-shape adjustments, and per-app custom icons. If you just want rounder icons without root, use Theme Park.

## Known issues and possible visual glitches

- Some icons may show an inner ring or leftover frame (the original squircle artwork is baked into cached bitmaps).
- Gradient or ray-pattern artwork may show color mismatch or cut lines at the corners.
- Custom icons with transparent corners may show a residual frame until the icon cache is cleared.
- After changing shape or custom icons, stale cached icons can remain until you tap Save settings or Clear icon DB.
- Long-press deep-shortcut popup icons are not shaped.
- Only tested on one device (see above); the module hooks internal One UI Home classes, so a Samsung update may break it even on the same device.
- The DB rewrite button may crash One UI Home; recommended: right after tapping Rewrite, immediately tap Clear icon DB + restart launcher & settings.
- Recovery: use Restore DB icons, or disable the module and reboot.

## Source

Source code, build instructions and issue tracking: https://github.com/King8eggs/OneUI-Icon-Shape

Licensed under GPL-3.0.
