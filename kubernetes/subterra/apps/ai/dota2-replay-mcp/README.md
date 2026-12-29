# Replay coaching for friends-party

This Flux app serves mcp-replay-dota2 1.2.0 over stateless MCP HTTP.
Agent Gateway routes /mcp/dota2-replay to port 3000 with its existing Hermes credential.
The friends-party profile, coaching instructions, and adapted DeepBlueCoding skill live on the Hermes PVC. Flux does not create or overwrite that profile.

## Compatibility

A public Turbo replay (9178085703) had Zstandard content at a .dem.bz2 URL.
The server checks the frame signature and retains the original bzip2 decoder.
The bundled Manta engine failed to parse the decoded demo. The second init container
builds the Python wrapper against dotabuff/manta v1.5.2, omitting a removed decal
callback and an obsolete protocol field. The wheel hashes target CPython 3.12 on
Linux amd64. Cold starts require PyPI, GitHub and the Go module proxy.

## Permissions and storage

- Cilium allows DNS and public TCP 443 and 80. Valve supplies some replay URLs over HTTP. Only Agent Gateway can reach the parser.
- The parser runs as UID 1000 with a read-only root filesystem and no Kubernetes API token. The parsed cache uses an 8 GiB PVC. The upstream default is 5 GiB with a seven-day expiry. The parser retains up to 1 GiB of raw demos in scratch storage, evicting the oldest first. Snapshot queries retrieve an evicted demo again if Valve still hosts it. Each snapshot is checked against the requested game clock within half a second.
- The gateway key is shared by Hermes. Standalone download and delete tools are removed at the server. The friends-party Telegram profile allows 15 replay analysis tools. No chat shell or filesystem access is needed.

## Acceptance checks

After deployment, verify the replay connection in the Hermes dashboard under the friends-party profile. Refresh the profile's MCP connections if needed.
Ask for a recent match review, a specific buyer's item timing and a review of a match with an expired replay.
Expect timestamped evidence, get_item_impact and an explicitly partial OpenDota report respectively.
Some games lack draft order. Use the actual roster and avoid guessing pick order.

To roll back, remove dota2-replay from platform_toolsets.telegram and mcp_servers in the profile,
remove the marked coaching block from SOUL.md and disable the dota2-coaching skill. Keep opendota and dota-pages.
