# OneUI Icon Shape

An LSPosed module (libxposed API 101) that forces a uniform icon shape on Samsung One UI Home — including legacy / non-adaptive icons that Samsung's icon tray normally leaves in the default squircle — plus the Settings app list and notification shade icons.

Developed and tested **only on the author's own phone and setup**: Galaxy S26 Ultra (SM-S9480), Android 17 / SDK 37, One UI Home 18.0.07.53 (`com.sec.android.app.launcher`), KernelSU + LSPosed 2.2.3 (libxposed API 101). It has not been tested on any other model, One UI version, or root setup. On other devices it may work, partially work, or not work at all.

## Features

- 15 icon shapes: diagonal cut, circle, rounded square, square, squircle, hexagon, octagon, diamond, pentagon, teardrop, learch, shield, heart, star
- Per-shape adjustments (each shape remembers its own): scale, rotation, corner smoothing, diagonal cut overlay, with reset
- Applies to home screen, app drawer, dock, folder icons, Settings app list, and notification shade icons and share sheet icons (check IntentResolver in LSPosed scope for the share sheet)
- Per-app custom icons (including system apps), applied by exact package name, with direct overlay; shape applies to custom icons after tapping Save settings
- Restore default icon per app while keeping the selected shape
- Icon DB tools: clear, rewrite, and restore One UI Home's icon cache database, plus a force-restart One UI Home button (root). DB rewrite verifies WAL checkpoint and SQLite integrity before writing back. DB push-back copies to a temp file first and aborts on failure without touching the live DB or old backup.
- Settings UI with Default / Material You theme switch
- Composes icons from the exact activity icon when available, avoiding Samsung's baked-in squircle inner frame (in-app alternate icons preserved)
- Notification and Settings icons compose from the raw app icon, avoiding Samsung's squircle inner frame; defaults only Master switch and Auto-fit on
- Inset/circular icons also get the shape applied

- Biometric prompt icons are shaped too (add the biometrics app to scope)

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

---

# OneUI Icon Shape（繁體中文）

一個 LSPosed 模組（libxposed API 101），強制 Samsung One UI Home 的圖示套用統一形狀——包括三星圖示托盤平常保留預設 squircle 的傳統（非自適應）圖示——並涵蓋設定 app 列表與通知欄圖示。

本模組**僅在作者本人的手機與環境測試過**：Galaxy S26 Ultra（SM-S9480）、Android 17／SDK 37、One UI Home 18.0.07.53（`com.sec.android.app.launcher`）、KernelSU + LSPosed 2.2.3（libxposed API 101）。其他機型、One UI 版本或 root 環境皆未測試，在其他裝置上可能可用、部分可用，或完全不能用。

## 功能

- 15 種圖示形狀：斜切、圓形、圓角方形、正方形、squircle、六角形、八角形、菱形、五角形、水滴、葉形、拱形、盾形、心形、星形
- 每種形狀可個別調整（各自記住設定）：縮放、旋轉、圓角平滑、斜切疊加，並可重置
- 套用範圍：主畫面、程式集、Dock、資料夾圖示、設定 app 列表、通知欄圖示、分享面板圖示（分享面板需在 LSPosed 作用域勾選 IntentResolver）
- 自訂個別 app 圖示（含 system app），以精確套件名套用、直接覆蓋；按 Save settings 後自訂圖示也會套形狀
- 逐 app 恢復預設圖示，同時保留選定的形狀
- 圖示 DB 工具：清除、改寫、復原 One UI Home 的圖示快取資料庫，另有強制重啟 One UI Home 按鈕（需 root）。DB 改寫寫回前會驗證 WAL checkpoint 與 SQLite 完整性。DB 寫回先複製到暫存檔，失敗就中止、不動現有 DB 與舊備份。
- 設定介面可切換 Default／Material You 主題
- 優先用 exact activity 圖示合成，避開三星預設 squircle 內框（app 內自訂替代圖示會保留）
- 通知欄與設定列表圖示用原始 app 圖示合成，避開 squircle 內框；預設只開 Master switch 與 Auto-fit
- 內縮／圓形圖示也會套用形狀

- 生物辨識視窗圖示也會套形狀（作用域需勾生物辨識 app）

## 系統需求

- 已 root 的 Samsung 裝置，LSPosed 支援 libxposed API 101
- 作用域：One UI Home（`com.sec.android.app.launcher`）、設定（`com.android.settings`）、SystemUI（`com.android.systemui`）
- 模組 app 需要 root 權限（套用形狀變更會清除桌面圖示快取）

## 與 Good Lock Theme Park 有何不同？

Theme Park 是三星官方、免 root 的主題工具：套用圖示主題包、顏色與特效到全機。本模組則直接 Hook One UI Home 的圖示管線（root + LSPosed），把選定的形狀強制套到每個圖示——包括 Theme Park 不處理的傳統圖示——並涵蓋設定與通知欄圖示、逐形狀調整與自訂個別圖示。只是想要圓一點的圖示、不用 root，用 Theme Park 就好。

## 已知問題與可能的破圖情況

- 部分圖示可能出現內圈或殘留外框（原始 squircle 素材已烘入快取 Bitmap）。
- 漸層或放射線條素材在角落可能出現顏色對不上或線條被截斷。
- 透明角落的自訂圖示可能殘留外框／陰影，清快取後消失。
- 改形狀或自訂圖示後，舊快取圖示可能保留到按 Save settings 或 Clear icon DB 為止。
- 長按深層捷徑彈出圖示未套形狀。
- 資料夾背景形狀為盡力而為。
- 僅測試一台裝置（見上）；本模組 Hook One UI Home 內部類別，三星更新後即使同一台裝置也可能失效。
- DB 改寫按鈕可能導致 One UI Home crash；推薦按完 Rewrite 後緊接著按 Clear icon DB + restart launcher & settings。
- 復原方式：用 Restore DB icons，或停用模組後重開機。

## 原始碼

原始碼、編譯說明與問題回報：https://github.com/King8eggs/OneUI-Icon-Shape

授權：GPL-3.0。
