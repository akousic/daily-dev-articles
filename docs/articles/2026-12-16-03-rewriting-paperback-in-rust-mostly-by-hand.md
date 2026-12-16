# Rewriting Paperback in Rust, mostly by hand

- **Source:** Lobsters
- **Rank (today):** #3
- **Ranking metrics:** RSS curated source
- **Published (UTC):** 2026-12-16 05:11
- **Original:** https://quin.fyi/posts/paperback-rust.html

## Summary

Rewriting Paperback in Rust, mostly by hand Paperback is my ebook and document reader. It started on May 19, 2025, as a C++ app, with wxWidgets for the interface and vcpkg for its dependencies. Six months later, I rewrote its core in Rust, and eleven weeks after that, there was no C++ left in it at all.

## Key Takeaways

- I rewrote it because I kept shipping memory bugs, and because I like Rust and its tooling a lot more than what C++ has to offer.
- The use-after-free Here's main_window::open_document, from early June 2025: std::unique_ptr<document> doc = par->load(path); // ...
- auto* data = new user_data; data->textbox = content; data->par = par; data->doc = doc.get(); page->SetClientObject(data); // ...

---
_Auto-generated daily digest entry._
