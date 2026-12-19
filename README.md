# cmbe

Voice codecs for sdrint that sdrint does not include,
as source code in SCL, sdrint's own small language.

| File | Codec | Used by |
|---|---|---|
| `ambe2.scl` | AMBE+2 (3600x2450) | DMR, NXDN, dPMR, Yaesu System Fusion, P25 Phase 2 |

sdrint downloads a file from here only when you ask it to (*Settings → Voice
codecs*), compiles it on your computer and keeps it as source. Nothing here is
a program, and sdrint's own downloads contain none of it. The language is
described in sdrint's `docs/scl.md`.

**AMBE+2 may be covered by patents where you live.** This is source code, a
written description of how the decoding can be done. Check the patent
situation where you live before compiling or using it.

`ambe2.scl` is a port of the AMBE+2 decoder of mbelib 1.3.4, under mbelib's
ISC license: see [LICENSE](LICENSE).
