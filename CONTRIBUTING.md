# Contributing

Read [README.md](README.md), [ARCHITECTURE.md](ARCHITECTURE.md) and [BUILD.md](BUILD.md). Provide a focused reproducer with protocol request/response, daemon/backend information and expected behavior. Preserve existing units, command names, result/error semantics, cancellation, connection ownership and target compatibility. Do not silently change the daemon protocol or imply features absent from the implementation.

Follow the existing code style, nullable annotations and XML documentation; avoid new warnings. Use controlled simulated protocol responses for regression tests where possible. Do not activate real transmitters or modify live equipment as routine validation. Report exact builds/tests and whether a physical device was available. Preserve the [MIT license](LICENSE) and existing attribution.
