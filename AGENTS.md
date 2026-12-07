# Radio agent instructions

Read [README.md](README.md), [ARCHITECTURE.md](ARCHITECTURE.md), [BUILD.md](BUILD.md) and [CONTRIBUTING.md).

- This library communicates with Hamlib rigctld over TCP. Preserve the separation between the client protocol and the external daemon/hardware; do not introduce a requirement for native Hamlib or direct radio-device access.
- Preserve command syntax, response framing, frequency units, error/result strings, cancellation, connection lifetime and factory caching. The protocol is plain TCP without authentication or TLS, and the current client is IPv4-only. Do not silently claim wider support.
- Keep the existing public API, package and target frameworks, including the historical SetRepaterShiftAsync spelling unless a compatible migration is agreed.
- Treat setters and especially transmission commands as state-changing operations. Use a controlled mock daemon for routine tests; never activate actual RF transmission without explicit authorization and appropriate test conditions.
- Follow existing code style and nullable contracts, document public API changes, avoid new warnings and preserve MIT attribution. Report build, test, backend and hardware coverage accurately.
