ZArray is a C++ class (v1.4) that allows SIMD vector arrays to be indexed by
integer equivalent in vector size vectors such as int8, int4, int2

© 2026 Dmitry Boldyrev. All rights reserved.

LICENSE: FREE for commercial and non-commercial use,
it is an ENJOYWARE and hope it speeds up your project for you. Credit mention
always welcome, as usual.

NEW (v1.4): compiles on its own (defines is_simd_vector, includes every header it
uses); no typedefs: use the simd_* types (simd_float4, simd_double8, simd_int4 ...).
Tested lane by lane on Apple Silicon / arm64 (macOS, iOS, Catalyst) and Intel x86_64,
universal binaries too. Writes (arr[idx] = v, scatter) are 1.3x - 1.9x faster on Apple
Silicon: all lanes' element indices at once (ii * SIZE + K: one vector shift + or),
then one plain store per lane. Fewer instructions on Intel x86_64 too.
scatter_contiguous() stores through a may_alias pointer (no strict-aliasing UB).
Reads (arr[idx], gather) load one lane at a time: NEON has no gather instruction.
The TBL fast path is gather_contiguous(b), for indices b, b+1, ... b+SIZE-1.
Same index in every lane? Use the plain arr[i]: one whole-vector load / store.


    Example usage: 

    ZArray<double4v> arr[1024], aVec = 0.0;
    for (int i=0; i<1024; i++) {
        arr[i] = double4{ i, -i,  M_PI, -M_PI };
    }
    int4v idx = { 0, 1, 100, 500 };
    
    aVec = arr[idx];  
    
    // aVec now contains: { 0.0, -1.0, 3.1415, -3.1415 }

    // lets change indexes to 10, 20, 30 and 40
    
    idx = int4{ 10, 20, 30, 40 };
    
    arr[idx] = aVec; 

    // now the arr contains:
    // arr[10][0] = 0.0; arr[20][1] = -1.0;  
    // arr[30][2] = 3.1415; arr[40][3] = -3.1415

    well you get the idea... 

Dmitry Boldyrev <subband@gmail.com>
