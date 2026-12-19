# cmbe

Voice codecs for sdrint that sdrint does not include, as source code in SCL,
sdrint's own small language, and the source of the SCL compiler so other
tools can use them too.

| File | Codec | Used by |
|---|---|---|
| `ambe2.scl` | AMBE+2 (3600x2450) | DMR, NXDN, dPMR, Yaesu System Fusion, P25 Phase 2 |

sdrint downloads a file from here only when you ask it to (*Settings → Voice
codecs*), compiles it on your computer and keeps it as source. Nothing here is
a compiled program, and sdrint's own downloads contain none of it.

**AMBE+2 may be covered by patents where you live.** This is source code, a
written description of how the decoding can be done. Check the patent
situation where you live before compiling or using it.

`ambe2.scl` is a port of the AMBE+2 decoder of mbelib 1.3.4, under mbelib's
ISC license: see [LICENSE](LICENSE).

## The compiler

`compiler/` holds the source of the SCL compiler and the machine that runs
what it compiles: `scl.h` and `scl.cpp`, plain C++17 with nothing but the
standard library. Add both files to your tool's build to compile and use
`ambe2.scl` (or any SCL source) yourself; they are under the same ISC license.

```cpp
#include "scl.h"
using namespace sdrint::scl;

Error err;
auto prog = compile(source, &err);            // source: the text of ambe2.scl
if (!prog) { /* err.text(): "line 3, column 7: ..." */ }

Machine m(prog);                              // one per thread
const Function* ecc_c0 = prog->function("ecc_c0");
int fr = m.reserve(4 * 24);                   // int fr[4][24], zeroed
for (int i = 0; i < 4 * 24; ++i)
    m.at(fr + i)->i = frame_bits[i];          // the 72-bit frame, deinterleaved
Slot errors;
if (!m.call(*ecc_c0, {Slot{fr}}, &errors)) { /* m.error() */ }
// read the corrected bits back from m.at(fr + i)->i, then m.clear()
```

Arrays and structs are passed by address (`reserve`), scalars by value. A
program can do nothing but compute: every array access is checked and each
call has a limit on its work, so a broken source gives wrong results but
cannot reach the rest of your program.

`ambe2.scl` provides the parts of mbelib's AMBE+2 decoder up to the speech
parameters: `ecc_c0`, `ecc_data`, `demodulate` and `decode_parms`; `struct parms` is laid out field for
field as mbelib's `mbe_parms`, so its result can go to mbelib's speech
synthesis.
