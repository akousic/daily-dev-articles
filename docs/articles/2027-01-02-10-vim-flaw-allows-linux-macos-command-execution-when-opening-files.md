# Vim flaw allows Linux, macOS command execution when opening files

- **Source:** Hacker News
- **Rank (today):** #10
- **Ranking metrics:** HN score 333
- **Published (UTC):** 2026-12-28 19:09
- **Original:** https://github.com/vim/vim/security/advisories/GHSA-f7c2-f595-5frh

## Summary

Arbitrary Command Execution via Key Codes Set from a Modeline in Vim < 9.2.1608 Date: 27.12.2026 Severity: High CVE: CVE-2026-160591 CWE: Improper Neutralization of Special Elements used in an OS Command ('OS Command Injection') (CWE-78) Summary A modeline can set terminal key codes, such as set <F9>=... or set <Char-nr>=..., even when 'modelinestrict' is on. This turns the responses that the terminal sends by itself, for example the answer to the cursor position request, into key presses, which can execute commands from the opened file without any key press by the user.

## Key Takeaways

- Description When an option is set, validate_opt_idx() in src/option.c enforces the restrictions for modelines and the sandbox.
- For a key code (t_xx or a <key> name) the option index is negative and the key code carries none of the option flags, so both the modeline check and the sandbox check are skipped: - in a modeline, the check only rejects options with the P_SECURE or P_NO_ML flag, and only consults the 'modelinestrict' whitelist for a non-negative option index, so a key code is always accepted; - in the sandbox, the check only rejects options with the P_SECURE flag, so a key code is accepted there as well.
- This also contradicts :help :set-termcap, which states that the t_xx options cannot be set from a modeline or in the sandbox.

---
_Auto-generated daily digest entry._
