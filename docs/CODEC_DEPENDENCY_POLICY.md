# Codec Dependency Policy


## License and dependency rules


## Build profiles

The per-transfer-syntax source of truth is
[`CODEC_CAPABILITY_MATRIX.md`](CODEC_CAPABILITY_MATRIX.md); the table below
summarizes build profiles and their gates.

| Profile | Scope | Dependency rule | Expected command |
|---------|-------|-----------------|------------------|
| `default` | Base parser, transfer syntax registry, native pixel data, Encapsulated Uncompressed frame assembly, bounded decompression/transcoding API, built-in pure-Go decoders including JPEG-LS Lossless, and explicit pure-Go RLE/JPEG-LS Lossless encoders. | No native codec libraries and no optional adapter module requirement. | `go test ./...`; `go build ./...`; `make check` |
| `jpeg2000` | Opt-in JPEG 2000 / HTJ2K still-image decoding for the controlled fixture-backed profile. | Adapter stays in `examples/codec-adapters/jpeg2000`; current dependency is pure Go, with documented clinical fallback gaps. | `make codec-jpeg2000-profile-check`; app-level `-tags jpeg2000` |
| `jpeg2000_openjpeg` | Opt-in OpenJPEG-backed JPEG 2000 Part 1 fallback for external/native codec-full validation; JPEG 2000 Part 2 and HTJ2K stay on the pure-Go fallback. | Adapter stays in `examples/codec-adapters/jpeg2000`; requires the OpenJPEG `opj_decompress` executable at runtime; default builds do not register it. | `make codec-jpeg2000-openjpeg-check`; app-level `-tags jpeg2000_openjpeg` |
| `jpegls_charls` | Optional JPEG-LS Near-Lossless and extended-mode adapter backed by a dynamically loaded CharLS shared library. | Nested optional module plus explicit `jpegls_charls` build tag; the native runtime must not enter the base module. | `make codec-jpegls-charls-check`; app-level `-tags jpegls_charls` |
| `jpegxl_djxl` | Opt-in JPEG XL still-image decoding through the `djxl` runtime from `libjxl`. An optional supervised `jpegxl-helper` worker may be started by Twin when packaged; it is not part of the base module. | Nested optional module plus explicit `jpegxl_djxl` build tag; requires the `djxl` executable at runtime; must not enter the base module. Current strategy is documented in `JPEGXL_DECODER_STRATEGY.md`. | `make codec-jpegxl-djxl-check`; app-level `-tags jpegxl_djxl` |
| `codecfull` | Fail-closed clinical/release profile combining all qualified still-image codecs. | Nested `examples/codecfull` module; requires CharLS 2.4.2, OpenJPEG 2.5.4, OpenJPH 0.31.0, and libjxl 0.11.2 at runtime. Packaging publishes licenses and `codec-capabilities.json`; the base module remains unchanged. | `make codecfull-check`; app-level `-tags codecfull` |

The nested `jpegls` adapter accepts an injected decoder. Applications that
start with `pixeldata/builtin` use `RegisterNearLossless` so the optional
backend cannot replace the qualified pure-Go Lossless decoder. `Register` and
`RegisterDefault` remain available to standalone adapter consumers that need
both JPEG-LS transfer syntax UIDs from the injected backend.

## Verification commands

Run these from `dicom-go/`:

```sh
# Default pure-Go module checks.
make check
CGO_ENABLED=0 go test ./...
CGO_ENABLED=0 go build ./...

# Policy guardrails for module manifests and required profile documentation.
make codec-policy-check

# Controlled recursive-discovery regressions; optionally select Bash 3.2.
go test ./scripts -run TestCodecPolicyRecursiveManifests -count=1
# DICOM_GO_POLICY_BASH=/path/to/bash-3.2 go test ./scripts -count=1

# Optional adapter module tests.
make codec-optional-check

# Requires the audited runtime paths documented in CODECFULL_PROFILE.md.
make codecfull-check
```

`make check` intentionally does not require native codec libraries. Optional
codec checks are explicit so CI and application builds can opt into them without
changing the default profile.

When updating Go dependencies, keep the OpenJPEG adapter in
[`dcmconv_openjpeg.mod`](../dcmconv_openjpeg.mod). A root `go mod tidy` also
examines tagged imports and can add the adapter to the default module.
Review both manifests and run the [OpenJPEG build](DCMCONV_PARITY.md)
separately from the default build.

The policy scanner supports Bash 3.2 and newer, including Git Bash. It inspects
`go.mod` and `go.sum` recursively under both codec example trees, including
hidden directories and paths containing spaces, without invoking `find`.
Directory symlinks are rejected with a diagnostic to avoid cycles and omitted
subtrees. These checks inspect dependency names; they do not replace license
review of an upstream dependency.


