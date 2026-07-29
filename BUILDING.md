# Building memvid-cli against the forked memvid-core

This repo is **memvid-cli 2.0.140** (extracted from [crates.io](https://crates.io/crates/memvid-cli))
with two patches that remove the 50 MB free-tier capacity gate for self-hosted use.
It builds against the forked core at
[`jfstgermain/memvid`](https://github.com/jfstgermain/memvid) instead of the published
`memvid-core` crate.

Upstream license: Apache 2.0 — patching and self-hosting is permitted.

## Why a fork exists

Upstream gates capacity in two places:

1. **memvid-core** (`src/memvid/mutation.rs`): `capacity_limit()` enforces a 50 MB
   `Tier::Free` ceiling (baked into every `.mv2` file's `ticket_ref`), and
   `ensure_mutation_allowed()` requires a paid "ticket" once the WAL grows past
   4/16 MB thresholds. Errors: `CapacityExceeded`, `TicketRequired`.
2. **memvid-cli** (`src/utils.rs`): `FREE_TIER_MAX_FILE_SIZE` (50 MB) feeds
   `ensure_api_key_for_large_file()` and `ensure_capacity_with_api_key()`, which
   refuse to write/query files past the cap without a paid API key.

Both are patched to a 1 TB practical ceiling. All patch sites are marked with
`FORK PATCH` comments — `grep -rn "FORK PATCH" .` in either repo lists them.

## Repository layout

The two repos must be checked out **side by side** — the CLI references the core
by absolute path:

```
~/dev/perso/
├── memvid/               # jfstgermain/memvid — forked memvid-core 2.0.140
└── memvid-cli-2.0.140/   # jfstgermain/memvid-cli — this repo
```

The wiring lives in this repo's `Cargo.toml`:

```toml
[patch.crates-io]
memvid-core = { path = "/Users/jstgerma/dev/perso/memvid" }
```

Cargo resolves `memvid-core` (and anything depending on it, e.g. `memvid-ask-model`)
to the fork for the whole build. If you move either repo, update this path.

## Prerequisites

```bash
# Rust toolchain (repo pins 1.90.0 via rust-toolchain.toml in the core repo)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y --default-toolchain 1.90.0
export PATH="$HOME/.cargo/bin:$PATH"
```

## Build

```bash
cd ~/dev/perso/memvid-cli-2.0.140
cargo build --release          # ~3 min cold, <1 min incremental
```

The binary lands at `target/release/memvid`. Verify:

```bash
./target/release/memvid --version   # memvid 2.0.140
./target/release/memvid stats /path/to/memory.mv2
# "Capacity:" line should show "1.0 TB total", not 50 MB
```

## Wiring Claude Code to the patched binary

The memvid MCP server (`~/dev/memvid-mcp`) shells out to whatever binary
`MEMVID_PATH` points at. In `~/.claude.json`:

```json
"memvid": {
  "type": "stdio",
  "command": "node",
  "args": ["/Users/jstgerma/dev/memvid-mcp/dist/index.js"],
  "env": {
    "MEMVID_PATH": "/Users/jstgerma/dev/perso/memvid-cli-2.0.140/target/release/memvid"
  }
}
```

Restart Claude Code after changing this. Existing `.mv2` files work as-is —
the 50 MB cap was enforced in code, not baked into the format.

⚠️ `cargo clean` deletes the binary your MCP server depends on. Rebuild with
`cargo build --release` if that happens.

## Verifying the patch works

```bash
cp your-memory.mv2 /tmp/test.mv2
for i in 1 2 3 4 5; do
  head -c 1500000 /dev/urandom | base64 > /tmp/payload.txt
  ./target/release/memvid put /tmp/test.mv2 --input /tmp/payload.txt
done
./target/release/memvid stats /tmp/test.mv2   # usage should exceed 50 MB
./target/release/memvid find /tmp/test.mv2 --query "something you remember"
rm /tmp/test.mv2 /tmp/payload.txt
```

The core repo also has `examples/fork_capacity_test.rs` which does the same
test through the library API:

```bash
cd ~/dev/perso/memvid
cargo run --release --example fork_capacity_test -- /tmp/test.mv2
```

## Updating to a new upstream version

When upstream releases a new version (e.g. 2.0.141):

1. **Core fork**: `cd ~/dev/perso/memvid && git fetch upstream && git merge upstream/main`
   (add `upstream` = `https://github.com/memvid/memvid.git` if not configured).
   Resolve conflicts around the `FORK PATCH` sites if upstream touched them —
   check whether they moved/added capacity gates.
2. **CLI**: download the new crate and re-apply:
   ```bash
   curl -sL https://static.crates.io/crates/memvid-cli/memvid-cli-<VERSION>.crate | tar xz
   # re-apply: [patch.crates-io] block in Cargo.toml
   # re-apply: FREE_TIER_MAX_FILE_SIZE 1TB patch in src/utils.rs
   # grep the new source for "pricing" / "FREE_TIER" to catch new gates
   ```
3. Rebuild: `cargo build --release`.
4. Re-run the verification steps above against a **copy** of a real memory file.

Expect maintenance: the vendor monetizes this boundary and may move or
obfuscate the checks in future versions.
