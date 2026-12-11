# Vercel Passport Python SDK is now available

- **Source:** Vercel
- **Rank (today):** #10
- **Ranking metrics:** RSS curated source
- **Published (UTC):** 2026-12-11 07:02
- **Original:** https://vercel.com/changelog/vercel-passport-python

## Summary

The Python SDK for Vercel Passport is now available. Reading and verifying visitor identities no longer means decoding and checking the token yourself. The SDK mirrors the helpers in @vercel/passport, with async and sync versions of each function.

## Key Takeaways

- Read the visitor’s identity in a route: from fastapi import FastAPIfrom fastapi.responses import JSONResponsefrom vercel.passport import get_identity app = FastAPI() @app.get("/api/me")async def me(): identity = await get_identity() if identity is None: return JSONResponse({"authenticated": False}, status_code=401) return identity get_identity() verifies the Passport token on each request.
- You can return the identity directly because the bearer token is left out of serialized output and logs.
- To send the visitor’s token to another backend, use require_identity(), which throws an error if the request has no token.

---
_Auto-generated daily digest entry._
