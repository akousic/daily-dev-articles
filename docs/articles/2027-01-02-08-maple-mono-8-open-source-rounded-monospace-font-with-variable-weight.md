# Maple Mono 8: open-source rounded monospace font with variable weight

- **Source:** Hacker News
- **Rank (today):** #8
- **Ranking metrics:** HN score 249
- **Published (UTC):** 2027-01-02 08:15
- **Original:** https://font.subf.dev/?v=8

## Summary

Maple Mono Smooth your agent flow A rounded monospace font for code, terminals, and AI conversations. With expressive italics, smart ligatures, and strict 2:1 CJK alignment. 01In Action Made for real workflows Dialog focus jumps to <body> when closing with Escape — restore focus to the trigger.

## Key Takeaways

- - if (ev.key === "Escape" && open()) setOpen(false); + if (ev.key === "Escape" && open()) { + ev.stopPropagation(); + closeAndRestoreFocus(); + } Captured the active trigger before open and restored focus via queueMicrotask when connected.
- ✓ 14 focus tests passed (0.38s) · Escape & backdrop restore trigger focus 02Design & Compare Design & comparison Distinction Browse characters Compare with other fonts # Maple Mono — Agent Notes> Calm, rounded monospace for **prompts**, **plans**, and **code** -> `v8.0`## Checklist- [x] Smart ligatures: `===`, `!==`, `=>`, `>>=`, `-|>`- [x] Normalizable symbols: `@agent`, `$HOME`, `&`, `%`, `Q`, `0` (port `8070`)- [x] In-browser font builder powered by WebAssembly| Variant | Width | Best For | Status || ------- | ----- | ------------------------------- | ------ || Default | 600u | Expressive coding & reading | Ready || Narrow | 550u | Dense diffs & split terminals | Ready || Slim | 500u | Wide tables & compact logs | Ready |03Weight & Width Variable weight, three widths 04Ligatures Smart ligatures, rich variety Special Ligatures Infinite Arrow Ligatures 05Multilingual Exact 2:1 CJK alignment 06Icons Crisp icons for modern terminals ╭──────────────────────────────────────────────────╮ │ maple-agent · variable · 0.82s │ ╰──────────────────────────────────────────────────╯ ❯ Tighten statusline icon spacing ▸ Read components/IconsSection.tsx ▸ Search "statusline" (3 matches) ▸ Edit IconsSection.tsx (+13 -24) ▸ Run pnpm run typecheck && build Build passed · 25 routes in 1.42s 0 errors · git diff --check clean ──────────────────────────────────────────────────── ❯ Ask anything… /model ──────────────────────────────────────────────────── subf in maple-font on variable v8.0 > ll .rw-r--r-- 4.3K 01-23 OFL.txt .rw-r--r-- 1.1K 12-24 Cargo.toml .rw-r--r-- 3.4K 12-23 config.json .rw-r--r-- 2.0K 12-23 pyproject.toml .rw-r--r-- 1.8K 12-26 build.py .rw-r--r-- 1.2K 12-26 task.py .rw-r--r-- 11K 11-14 README.md drwxr-xr-x 384B 12-25 crates drwxr-xr-x 480B 12-25 scripts drwxr-xr-x 832B 12-23 sources .rw-r--r-- 209K 12-23 uv.lock drwxr-xr-x 608B 12-26 website maple-font ├── crates │ ├── maple-font-core │ │ ├── transform.rs │ │ └── Cargo.toml │ └── maple-font-wasm ├── scripts │ └── master_transform.py ├── website │ ├── src/components │ │ ├── ExportDialogContent.tsx │ │ └── ChooseLivePreview.tsx │ ├── package.json │ └── DESIGN.md ├── build.py ├── OFL.txt └── uv.lock ┌────────────────────────────────────────────────────┐ │ Build complete 1.42s │ ├────────────────────────────────────────────────────┤ │ Latin ██████████████████████████████████ 100% │ │ CJK CN ███████████████████████████░░░░░░░ 80% │ │ Nerd ██████████████████████████████████ 100% │ │ WASM ██████████████████████████████████ 100% │ ├────────────────────────────────────────────────────┤ │ Output 25 routes · 0 errors · 18.4 MB │ └────────────────────────────────────────────────────┘ Variant Comparison NF (Default) Full-width icons on monospace grid NF Mono Strict 1-cell fixed width NF Propo Natural proportional icon width 07Customization Your style, your font Or let AI read the custom guide and help pick a build — .
- Shared Regular Italic class Test { private name: string; @Log public query(): void { console.log(`Hello, ${this.name} -->`); }} 08FAQ What people ask For Latin-only coding, start with Maple Mono (static TTF).

---
_Auto-generated daily digest entry._
