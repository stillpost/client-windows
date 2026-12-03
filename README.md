# Stillpost for Windows

Native Windows client for Stillpost — C#/.NET 8 (WinUI 3), speaking SPT/1
through the Rust protocol core (`stillpost/protocol`) over its versioned
C ABI via P/Invoke. Clean-room against the specification and conformance
vectors; `stillpost/client-web` remains the reference implementation until
this client reaches parity.

**Status: scaffold.** Implementation begins with the public client move
(roadmap: after Tier 4). The FFI contract is documented once, in the
hardened client's `docs/FFI.md`, and shared by every native client.

Platform commitments: keys in the Windows Certificate/Key store backed by
TPM via CNG (DPAPI only for the wrapping layer, never for key material),
native toast notifications, screen-capture policy where Windows permits,
certificate pinning from the first build. No webview, no third-party
network calls.

Apache-2.0, like the protocol and the web client.
