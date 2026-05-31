# COSMIC Files — always-visible "Copy path" context menu item

A small patch for [`cosmic-files`](https://github.com/pop-os/cosmic-files) (the Pop!_OS
COSMIC file manager) that shows **"Copy path" as a permanent right-click context-menu
item**, next to "Copy".

> COSMIC Files 우클릭 메뉴에 **"경로 복사" 항목을 항상 표시**되도록 한 패치.
> 대상 환경: Pop!_OS COSMIC 데스크톱.

- **Patch:** [`cosmic-files-copy-path.patch`](./cosmic-files-copy-path.patch)
- **Base commit:** `bf01bb3` of [pop-os/cosmic-files](https://github.com/pop-os/cosmic-files) (v1.0.14)
- **License:** GPL-3.0-only (same as cosmic-files — this is a derivative work)

---

## Why / 동기

cosmic-files already has a **Copy path** action (`Action::CopyPath`, bound to
`Ctrl+Shift+C`), but in the right-click context menu it's **hidden behind the Shift
modifier**: by default the menu shows "Copy", and only when you hold **Shift** while
right-clicking does "Copy" get *replaced* by "Copy path". So most users never discover it.

> cosmic-files엔 이미 "경로 복사" 기능이 있지만, 우클릭 메뉴에서는 **Shift를 누른 채
> 우클릭해야만** "복사"가 "경로 복사"로 바뀌어 나타납니다. 그래서 평소엔 안 보입니다.

This patch makes **both "Copy" and "Copy path" always appear** as separate items, so the
path-copy is one click away without any modifier key.

## What it changes / 변경 내용

In `src/menu.rs`, the context menu had (in two places — selected files and desktop
entries):

```rust
if modifiers.shift() && !modifiers.control() {
    children.push(menu_item(fl!("copy-path"), Action::CopyPath).into());
} else {
    children.push(menu_item(fl!("copy"), Action::Copy).into());
}
```

replaced with:

```rust
children.push(menu_item(fl!("copy"), Action::Copy).into());
children.push(menu_item(fl!("copy-path"), Action::CopyPath).into());
```

It also fixes the awkward Korean translation in `i18n/ko/cosmic_files.ftl`
(`복사 경로` → `경로 복사`).

| File | Change |
|---|---|
| `src/menu.rs` | "Copy" and "Copy path" both shown always (2 occurrences), instead of Shift-toggling between them |
| `i18n/ko/cosmic_files.ftl` | `copy-path` 번역 `복사 경로` → `경로 복사` |

## Build & install / 빌드·설치

Build dependencies (one-time, needs sudo):

```bash
sudo apt-get install -y cargo rustc just libclang-dev libglib2.0-dev libxkbcommon-dev pkg-config
```

Clone cosmic-files, apply the patch, build:

```bash
git clone https://github.com/pop-os/cosmic-files.git
cd cosmic-files
git apply /path/to/cosmic-files-copy-path.patch
# libclang for bindgen-based deps:
export LIBCLANG_PATH=/usr/lib/llvm-18/lib
cargo build --release          # result: target/release/cosmic-files
```

Install (needs sudo — back up the original first):

```bash
sudo cp -a /usr/bin/cosmic-files /usr/bin/cosmic-files.bak
sudo install -Dm0755 target/release/cosmic-files /usr/bin/cosmic-files
```

Apply: close any open Files windows, then reopen — the new binary is used on next launch.
Right-click a file → both **Copy** and **Copy path** appear.

## Recovery / 복구

```bash
sudo cp -a /usr/bin/cosmic-files.bak /usr/bin/cosmic-files
```

## Caveats / 주의

- **A system package update will overwrite `/usr/bin/cosmic-files` with the stock build** —
  rebuild & reinstall after updates.
- The patch is pinned to base commit `bf01bb3` (v1.0.14). On a newer cosmic-files the
  context-menu code may have moved; re-derive the same two-line change if `git apply` fails.
