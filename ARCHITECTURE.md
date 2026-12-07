# Architecture

See [README.md](README.md) for usage and framework requirements. The single project [RigCtlConnection](RigCtlConnection) is packaged as LTRData.RigCtlConnection and uses the LTRData.RigCtl namespace.

| Component | Responsibility |
| --- | --- |
| [RadioConnection.cs](RigCtlConnection/RadioConnection.cs) | TCP connection, rigctld command/response exchange, radio queries and controls. |
| [RadioConnectionFactory.cs](RigCtlConnection/RadioConnectionFactory.cs) | IConfiguration-based host selection and weakly cached connections. |
| [RadioValues.cs](RigCtlConnection/RadioValues.cs) | Parsing and formatting signal/SWR/ALC values and mode-dependent tuning defaults. |

A caller communicates through RadioConnection to a separately configured Hamlib rigctld process. That daemon owns access to the actual radio and its backend. Available commands and modes depend on the daemon and device. Keep protocol operations separate from hardware implementation.

The current client uses IPv4 sockets and the plain rigctld protocol. Factory configuration uses RigCtlHost, defaulting to rigctl and port 4532. DNS selection does not iterate through alternatives. Factory caching uses weak references; callers retain their own reference and coordinate lifetime. ResetConnection forgets the cached reference rather than disposing an existing connection.

Most command methods are asynchronous, accept cancellation tokens and return response strings; setters should be checked against RadioConnection.ResultOK (RPRT 0). Do not conflate a daemon error response with a transport exception. Frequency parameters use Hz. Commands that change radio state or request transmission require separate authorization and testing conditions.
