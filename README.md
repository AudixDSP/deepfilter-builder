# deepfilter-builder

Automated CI/CD build pipeline that compiles the [DeepFilterNet](https://github.com/Rikorose/DeepFilterNet) native C-API library (`df.dll`) for Windows x64 and publishes versioned, standalone release bundles.

---

## What This Builds

| Artifact | Format | Description |
|---|---|---|
| `df.dll` | Windows x64 DLL | Standalone shared library — DeepFilterNet C-API (no Python, no PyTorch runtime) |
| `df.lib` | MSVC Import Lib | Import library for C/C++ linkers |
| `deep_filter.h` | C Header | C function declarations generated via `cbindgen` |
| `DeepFilterNet3.tar.gz` | Model Archive | Standard model weights |
| `DeepFilterNet3-LL.tar.gz` | Model Archive | Low-latency model (zero lookahead) |
| `deepfilter-windows-x64.zip` | Release Bundle | Standard zip format archive with clean directory structure |
| `SHA256SUMS.txt` | Checksums | SHA-256 checksum for verifying `deepfilter-windows-x64.zip` |

The library is compiled with features `capi,tract`:
- **`capi`** — C foreign function interface (`df_create`, `df_process_frame`, `df_free`)
- **`tract`** — pure-Rust ONNX inference engine (no external runtime dependencies)

---

## Release Package Layout

Each release bundle contains a clean, non-redundant hierarchy:

```
deepfilter-windows-x64/
├── lib/
│   ├── df.dll
│   └── df.lib
├── include/
│   └── deep_filter.h
├── models/
│   ├── DeepFilterNet3.tar.gz
│   └── DeepFilterNet3-LL.tar.gz
└── README.md
```

---

## C-API Reference (`deep_filter.h`)

| Function | Signature | Description |
|---|---|---|
| `df_create` | `df_create(model_path: *const c_char, atten_lim: f32, log_level_warn: bool) -> *mut DFState` | Instantiates filter state using specified `.tar.gz` model |
| `df_process_frame` | `df_process_frame(st: *mut DFState, input: *mut f32, output: *mut f32) -> i32` | Processes a single audio frame in-place or out-of-place |
| `df_free` | `df_free(st: *mut DFState)` | Releases filter state and internal model allocations |

---

## Usage Example (C / Python ctypes)

```python
import ctypes

lib = ctypes.CDLL("lib/df.dll")
lib.df_create.argtypes = [ctypes.c_char_p, ctypes.c_float, ctypes.c_bool]
lib.df_create.restype = ctypes.c_void_p

# Initialize with low-latency model
state = lib.df_create(b"models/DeepFilterNet3-LL.tar.gz", 100.0, False)
```

---

## Triggering a Release

### Via GitHub Actions UI

1. Go to **Actions → Release DeepFilter Bundle → Run workflow**
2. Enter a version tag (e.g. `v1.0.0`)
3. Click **Run workflow**

### Via Git Tag Push

```bash
git tag v1.0.0
git push origin v1.0.0
```

---

## Upstream & Releases

- **Releases:** [AudixDSP/deepfilter-builder Releases](https://github.com/AudixDSP/deepfilter-builder/releases)
- **Upstream Repository:** [Rikorose/DeepFilterNet](https://github.com/Rikorose/DeepFilterNet)
- **Upstream License:** MIT / Apache-2.0

## License

Build scripts and CI workflows in this repository are licensed under the [MIT License](./LICENSE).  
Upstream DeepFilterNet retains its original **MIT / Apache-2.0** licenses.
