# MoonVeil Deobfuscator

moonveil deobfuscator — supports 1.4.4 + 1.4.5 · MIT

by **LeakD** · [https://leakd.fr](https://leakd.fr)

---

```bash
git clone https://github.com/prostone4/Moonveil-1.4.5-Deobfuscator
```

```bash
dotnet build MoonVeil.slnx -c Release
dotnet MoonVeil/bin/Release/net10.0/MoonVeil.dll script.lua
dotnet MoonVeil/bin/Release/net10.0/MoonVeil.dll script.lua -o out.lua
```

> requires .NET 10 SDK + `luau` on PATH

## Discord bot

[`bot/`](bot/) contains the bgdeobf Discord bot (Rust): `/deobf` and `!uwu`
run the compiled deobfuscator from Discord with file/URL inputs, progress
cards, and zip delivery for large results. It handles Bacon Guard / FORGE
and packed stream deliveries, and produces labelled MoonVeil behaviour
reconstructions. See [`bot/README.md`](bot/README.md) to run or deploy it
(Dockerfile builds from the `bot/` directory).
