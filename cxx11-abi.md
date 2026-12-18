# C++ standard library ABI and artifact naming

The Linux builds use GNU libstdc++'s dual ABI. The `_GLIBCXX_USE_CXX11_ABI`
setting controls the ABI of types such as `std::string` and
`std::filesystem::path`; it is independent of the glibc compatibility level.

`glibc2_17`, `glibc2_24`, and `glibc2_28` identify the minimum glibc version
targeted by a build. They do not identify the libstdc++ ABI. A glibc 2.17
build can use either ABI, depending on the compiler and CMake setting.

For Linux artifacts that provide both libstdc++ variants, the repository uses
the PyTorch-style suffix convention:

| Filename suffix | `_GLIBCXX_USE_CXX11_ABI` | ABI |
| --- | ---: | --- |
| no suffix | `0` | Old GCC 4-compatible copy-on-write ABI |
| `-cxx11-abi` | `1` | C++11/new libstdc++ ABI |

For example:

```text
onnxruntime-linux-x64-static_lib-1.32.0-glibc2_17.zip
onnxruntime-linux-x64-static_lib-1.32.0-glibc2_17-cxx11-abi.zip
```

The same convention is used for AArch64 glibc 2.17 artifacts. Cache keys,
build directories, release assets, Hugging Face files, and GitHub Actions
artifact names must all use the same suffix.

The glibc 2.24 and 2.28 workflows currently publish one stock-GCC build with
the C++11 ABI. Their names may omit the suffix when there is only one variant;
the build configuration and validation still determine the actual ABI.

The macOS artifacts do not use `_GLIBCXX_USE_CXX11_ABI`; Apple Clang uses
libc++, so the Linux suffix convention does not apply to them. The universal2
macOS archive is assembled from separately built arm64 and x86_64 archives so
each slice retains ONNX Runtime's `cpuinfo` support.
