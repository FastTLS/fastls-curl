fcurl v0.2.4 pins imitate v0.1.4 and the verified Chrome 159, Firefox 162 and Edge 159 browser catalog. Existing transport defaults, request limits and Cookie behavior are unchanged. The frozen browser-upgrade candidate passed five-platform regressions and installed archive checks, Linux race and the five-minute resource check in run 49936334649. Final v0.2.4 archives receive five-platform identity and installation checks, and are promoted without rebuilding. Published tags and prior assets are retained.

fcurl v0.2.3 reports the linked imitate version dynamically. The v0.2.2 executable already linked imitate v0.1.3 and used the updated data, but its --version description still contained a hard-coded 0.1.2 string. Published v0.2.2 assets and tags are retained.

fcurl v0.2.2 pins imitate v0.1.3 with verified Windows Chrome 158, Edge 158 and Firefox 160 profiles. Use explicit --profile canonical IDs; existing defaults are preserved. Five-platform runtime/install checks, Linux race and five-minute resource checks passed in run 44999612010. This data update does not change transport or Cookie mechanisms.

fcurl v0.2.1 fixes two single-request compatibility issues.

- --data-urlencode now gives '=' precedence over '@': a@b=c is sent as a field instead of opening b=c as a file.
- Netscape Cookie persistence preserves the precedence of equal-path, same-name host/domain cookies. Updates retain creation order; deletion and recreation assign a new position. Files interoperate with curl in both directions, including duplicate/expired records.

Historical creation order already lost by v0.2.0's alphabetical Cookie serialization cannot be reconstructed from those old files.

Download the archive for Linux amd64/arm64, macOS amd64/arm64 or Windows amd64, verify SHA256SUMS, unpack and run `fcurl --version`. Source installation: `go install github.com/FastTLS/fastls-curl/cmd/fcurl@v0.2.1` (Go 1.26+).

Validation: CI run 41317439501 at c7b83c0cb828c540519d93ff3ac7ca2d729872b4 passed five-platform regressions and installed archive checks, Linux race and a five-minute Cookie import/receive/atomic-save resource check (5,797 requests; retained heap 2,171,208 -> 2,268,488 bytes; goroutines 3 -> 3). Release preparation changes only version, documentation and evidence metadata; exact release candidates receive five-platform identity and installation checks. This is not full throughput or hour-long stability certification.

Release archives are promoted from the exact installed CI candidates. BUILD.json, RELEASE.json and SOURCE_VERIFICATION.json link source, toolchain, dependency digests and runtime evidence. Existing request limits and planned features remain documented in COMPATIBILITY.md and DEVELOPMENT_V0.2.md.
