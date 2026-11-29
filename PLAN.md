# Plan

Human check each step. Claude do next step only after ok.

## Next
- [x] Move from Texel ext/libtex (history kept). Texel uses it as submodule.
- [x] Native libtex: SSE4.1 backend in vec.h (+ scalar fallback), MSVC + clang / gcc native build (platform.h), native hash test vs wasm (blocks bit identical). Needed by NoiseBuilder.
- [x] TGA header writer (tex_tga_pixels has rows only), so users need no own TGA code. NoiseBuilder already rounds like libtex (round(v * 255)).
- [x] Bump map -> normal map (tex_bump_normal, bump.h), from Meshlet.
- [ ] Wider SIMD in encoders (BC7 / BC6H index pick, 8 pixels per step) where blocks stay bit identical.

## GPU (DX12)
- [ ] Decide: DX12 only (NoiseBuilder) or WebGPU too (Texel / Meshlet wasm). Test = decode error within CPU error x 1.0x, not hash (GPU float not bit same).
- [ ] gpu.h: tex_gpu_* API: caller gives ID3D12Device + queue + buffers. No alloc, no globals. C with COBJMACROS.
- [ ] BC1 compute shader (HLSL text in header, dxc compile check in CI / tests). One thread per block. PCA + lsq, no Best search.
- [ ] BC4 / BC5 shader.
- [ ] BC7 shader: modes 6 / 1 / 5 (Fast path).
- [ ] BC6H shader: Fast path.
- [ ] Windows test driver: GPU vs CPU error per texture, timing.
- [ ] Best paths on GPU (one thread group per block, partitions in parallel).
