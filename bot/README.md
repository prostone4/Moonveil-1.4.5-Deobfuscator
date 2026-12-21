# bgdeobf Discord bot

Discord bot for the `bgdeobf` deobfuscator (Bacon Guard / FORGE payloads,
packed stream deliveries, and MoonVeil behaviour reconstructions). It is a
self-contained Rust project in this folder; the MoonVeil C# deobfuscator in
the repository root remains a separate tool.

## Commands

- `/deobf file:<attachment>` or `/deobf url:<raw url>`
- `!uwu` + a `.lua` attachment, `!uwu <raw url>`, or reply to a message
  that has a file/URL with `!uwu`
- Right-click a message with an attachment → Apps → **Deobfuscate file**
- `!moonveil` asks for a MoonVeil behaviour reconstruction instead

Add `trace` for a fake-Roblox report, or `sandbox` to run the file as given.

## Formats

- `.lua` / `.luau` / `.txt`, up to `MAX_MB` (default 3 MB)
- Classic Bacon Guard / FORGE VM loaders
- Packed stream deliveries: packed-string stage → RSA-OAEP/AES encrypted
  stream payload
- GitHub `blob`, Pastebin, Gist, and Bacon paste `/raw/` links are fetched
  automatically

## Run locally

```bash
cargo build --locked --release -j 1 --bin bgdeobf
./target/release/bgdeobf --check   # requires lua_bin/ tools beside the binary
cp .env.example .env               # set DISCORD_TOKEN
./target/release/bgdeobf --bot
```

Termux: `bash tools/setup-termux.sh` installs Rust/Luau and builds the bot.

## Deploy (Docker / Railway)

The `Dockerfile` in this folder builds everything from this directory:

- build context: `bot/`
- Railway: set the service root directory to `/bot` so the Dockerfile and
  the smoke-test fixture (`test/samples/safe_vm.lua`) resolve correctly

Required environment: `DISCORD_TOKEN`. Optional paste-fetch fallback:
`GH_PASTE_TOKEN` (GitHub token with `repo` + `workflow` scopes, used to
capture Bacon paste payloads through GitHub Actions runners when direct
downloads from the host are baited). See `.env.example`.

## Verify

```bash
cargo test --locked -j 1
```
