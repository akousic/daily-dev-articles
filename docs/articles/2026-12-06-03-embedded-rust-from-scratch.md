# Embedded Rust from Scratch

- **Source:** Lobsters
- **Rank (today):** #3
- **Ranking metrics:** RSS curated source
- **Published (UTC):** 2026-12-06 00:52
- **Original:** https://rodrigodd.github.io/2026/12/05/rust-embedded-from-scratch.html

## Summary

Embedded Rust from Scratch I recently got a small microcontroller, and I thought it would be a good opportunity to learn the fundamentals of ARM-based microcontrollers at a deeper level, and how to write Rust code for them. Throughout this post, I will go over how to create a Rust application for a microcontroller without relying on any third-party solutions. I will try not to assume any prior knowledge of microcontrollers or Rust on the reader’s part, so I hope you can follow along even if you are not familiar with them (though the post will not teach you Rust).

## Key Takeaways

- All the code in this post can be found in this repository, and many code blocks include a direct link to a specific revision of the corresponding file.
- Knowing Your Target First thing, we need to know what kind of hardware we are targeting.
- In my case, I have a Microchip PIC32CM PL10 Curiosity Nano Evaluation Kit, which includes the PIC32CM6408PL10048 microcontroller, a “Nano Debugger” USB interface (for powering and accessing the debug and serial ports of the microcontroller), an LED, a button and a capacitive touch button.

---
_Auto-generated daily digest entry._
