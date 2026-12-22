# Rattle, Anthropic's new language: 70% from open source, under 6% net-new code?

- **Source:** Hacker News
- **Rank (today):** #10
- **Ranking metrics:** HN score 217
- **Published (UTC):** 2026-12-22 17:56
- **Original:** https://www.garygitton.com/notes/rattle-lineage-audit

## Summary

rust [DIFF] 64.5k LOC Nearly / Close · NOTICE: 'wrote from memory' · No Rust header · Dec 14 symlink rattle/NOTICE line 100 documents that 'The earlier Rattle wrote some bodies from memory of it, that of hash/sip.rt among them'; lacks Rust copyright header and was linked into third_party/ on Dec 14. Destination: rattle/library/third_party/rust/core/src/hash/sip.rt 1. Upstream Rust (rust-lang/rust) — library/core/src/hash/sip.rs :: compress!

## Key Takeaways

- GitHub #L78–L92 ↗ 78 │ $v0 = $v0.wrapping_add($v1); 79 │ $v2 = $v2.wrapping_add($v3); 80 │ $v1 = $v1.rotate_left(13); 81 │ $v1 ^= $v0; 82 │ $v3 = $v3.rotate_left(16); 83 │ $v3 ^= $v2; 84 │ $v0 = $v0.rotate_left(32); 85 │ 86 │ $v2 = $v2.wrapping_add($v1); 87 │ $v0 = $v0.wrapping_add($v3); 88 │ $v1 = $v1.rotate_left(17); 89 │ $v1 ^= $v2; 90 │ $v3 = $v3.rotate_left(21); 91 │ $v3 ^= $v0; 92 │ $v2 = $v2.rotate_left(32); ↓ The rotation constants (13, 16, 32, 17, 21, 32) come from the public SipHash-2-4 spec; the key attribution detail is rattle/NOTICE#L100 noting that the unpublished earlier Rattle wrote hash/sip.rt 'from memory' of Rust's core before the Dec 14 symlink pass.
- Rattle (3237c14, 'from memory' + Dec 14 symlink) — core/src/hash/sip.rt :: write_word GitHub #L45–L56 ↗ 45 │ let v0 = wrapping_add(self.v0, v1); 46 │ let v2 = wrapping_add(self.v2, v3); 47 │ let v1 = (v1 << 13 | v1 >> 51) ^ v0; 48 │ let v3 = (v3 << 16 | v3 >> 48) ^ v2; 49 │ let v0 = v0 << 32 | v0 >> 32; 50 │ 51 │ let v2 = wrapping_add(v2, v1); 52 │ let v0 = wrapping_add(v0, v3); 53 │ self.v1 = (v1 << 17 | v1 >> 47) ^ v2; 54 │ self.v3 = (v3 << 21 | v3 >> 43) ^ v0; 55 │ self.v2 = v2 << 32 | v2 >> 32; 56 │ self.v0 = v0 ^ word; memchr [DIFF] 304 LOC Nearly / Close · NOTICE: 'originals have no header' · Dec 13 symlink rattle/NOTICE line 22 notes that 'The originals of memchr...
- have no header': rewritten without an upstream header and linked into third_party/ during the Dec 13 pass.

---
_Auto-generated daily digest entry._
