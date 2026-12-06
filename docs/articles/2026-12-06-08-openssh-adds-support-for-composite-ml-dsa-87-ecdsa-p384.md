# OpenSSH adds support for composite ML-DSA 87 / ECDSA p384

- **Source:** Hacker News
- **Rank (today):** #8
- **Ranking metrics:** HN score 391
- **Published (UTC):** 2026-12-06 05:37
- **Original:** https://github.com/openssh/openssh-portable/commit/fc6f265302adcbf88c5b4273e9cc9f4e5f81ab94

## Summary

| | | 1 | | - /* $OpenBSD: ssh-keygen.c,v 1.513 2026/12/03 08:40:32 djm Exp $ */ | | | 1 | + /* $OpenBSD: ssh-keygen.c,v 1.514 2026/12/05 00:42:45 djm Exp $ */ | | 2 | 2 | /* | | 3 | 3 | * Author: Tatu Ylonen <ylo@cs.hut.fi> | | 4 | 4 | * Copyright (c) 1994 Tatu Ylonen <ylo@cs.hut.fi>, Espoo, Finland | | @@ -273,6 +273,10 @@ ask_filename(struct passwd *pw, const char *prompt) | | 273 | 273 | case KEY_MLDSA44_ED25519_CERT: | | 274 | 274 | name = _PATH_SSH_CLIENT_ID_MLDSA44_ED25519; | | 275 | 275 | break; | | | 276 | + case KEY_MLDSA87_P384: | | | 277 | + case KEY_MLDSA87_P384_CERT: | | | 278 | + name = _PATH_SSH_CLIENT_ID_MLDSA87_P384; | | | 279 | + break; | | 276 | 280 | default: | | 277 | 281 | fatal("bad key type"); | | 278 | 282 | } | | @@ -1051,6 +1055,10 @@ do_gen_all_hostkeys(struct passwd *pw) | | 1051 | 1055 | #ifdef USE_MLDSA | | 1052 | 1056 | { "mldsa44-ed25519", "MLDSA44-ED25519", | | 1053 | 1057 | _PATH_HOST_MLDSA44_ED25519_KEY_FILE }, | | | 1058 | + # ifdef WITH_OPENSSL | | | 1059 | + { "mldsa87-p384", "MLDSA87-P384", | | | 1060 | + _PATH_HOST_MLDSA87_P384_KEY_FILE }, | | | 1061 | + # endif /* WITH_OPENSSL */ | | 1054 | 1062 | #endif | | 1055 | 1063 | { NULL, NULL, NULL } | | 1056 | 1064 | }; | | @@ -3444,8 +3452,8 @@ usage(void) | | 3444 | 3452 | fprintf(stderr, | | 3445 | 3453 | "usage: ssh-keygen [-q] [-a rounds] [-b bits] [-C comment] [-f output_keyfile]\n" | | 3446 | 3454 | " [-m format] [-N new_passphrase] [-O option]\n" | | 3447 | | - " [-t ecdsa\|ecdsa-sk\|ed25519\|ed25519-sk\|mldsa44-ed25519\|rsa]\n" | | 3448 | | - " [-w provider] [-Z cipher]\n" | | | 3455 | + " [-t ecdsa\|ecdsa-sk\|ed25519\|ed25519-sk\|mldsa44-ed25519\|\n" | | | 3456 | + " mldsa87-p384\|rsa] [-w provider] [-Z cipher]\n" | | 3449 | 3457 | " ssh-keygen -p [-a rounds] [-f keyfile] [-m format] [-N new_passphrase]\n" | | 3450 | 3458 | " [-P old_passphrase] [-Z cipher]\n" | | 3451 | 3459 | #ifdef WITH_OPENSSL | | | 0 commit comments

## Key Takeaways

- Read full article for details.

---
_Auto-generated daily digest entry._
