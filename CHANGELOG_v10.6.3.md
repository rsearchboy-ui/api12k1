# V10.6.3 — Vercel Playwright libatomic runtime fix

- Bundles `api/lib/libatomic.so.1` for the Linux x86_64 Vercel Python runtime.
- Sets `LD_LIBRARY_PATH` before Playwright is imported so its spawned Node driver can load the bundled shared library.
- Adds health diagnostics for the bundled library's presence.
- Preserves Browserbase CDP session lifecycle and existing browser navigation/link collection features.

The bundled library is an x86_64 Linux shared object. Deploy using Vercel's standard x86_64 Python runtime. A live Browserbase connection test still requires deployment with the user's Browserbase credentials.
