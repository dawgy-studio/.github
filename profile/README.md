<p align="center">
  <a href="https://daw.gy">
    <img src="./banner.svg" alt="DAWgy Studio — Free Browser DAW for Humans and AI Agents" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://studio.daw.gy"><strong>Launch Studio</strong></a>
  &nbsp;·&nbsp;
  <a href="https://daw.gy/mcp"><strong>MCP Guide</strong></a>
  &nbsp;·&nbsp;
  <a href="https://daw.gy/mobile"><strong>Mobile DAW</strong></a>
  &nbsp;·&nbsp;
  <a href="https://daw.gy/guides"><strong>Production Guides</strong></a>
  &nbsp;·&nbsp;
  <a href="https://daw.gy/dawproject-reaper"><strong>DAW Interchange Guide</strong></a>
  &nbsp;·&nbsp;
  <a href="https://studio.daw.gy/tools"><strong>Free Audio Tools</strong></a>
  &nbsp;·&nbsp;
  <a href="https://daw.gy/pricing"><strong>Pricing</strong></a>
</p>

---

**DAWgy Studio** is a local-first desktop and mobile browser DAW with free full-resolution WAV, FLAC, MIDI, and `.dawproject` export, a built-in AI producer sidepanel, and a hosted **Model Context Protocol (MCP)** server that edits real multi-track sessions — never opaque baked audio.

We open-source our standalone audio-thread DSP engines, WebAssembly cores, and public MCP tooling under permissive licenses so musicians, WebAudio engineers, and AI-agent builders can inspect, benchmark, and build on them directly.

## Open-Source Repositories

| Repository | Stack | Footprint | License | What it does |
| --- | --- | --- | --- | --- |
| [**`dawgy-mcp`**](https://github.com/dawgy-studio/dawgy-mcp) | TypeScript · JSON Schema · MCP | 18 compact / 192 expert tools | MIT | Official `server.json` registry manifest, machine-readable MCP tool contract, the `dawgy-producer` Agent Skill, client configs, and reproducible verification workflows. |
| [**`dawgy-nam-wasm`**](https://github.com/dawgy-studio/dawgy-nam-wasm) | Rust `#![no_std]` · WASM · TypeScript | **31 KB** `.wasm` | MIT | Pure-Rust, zero-dependency, zero-allocation Neural Amp Modeler (`.nam` WaveNet + LSTM) + 48 kHz cabinet IR convolver + 3-band tone stack for browser `AudioWorklet` and native Rust. |
| [**`dawgy-dsp-core`**](https://github.com/dawgy-studio/dawgy-dsp-core) | Rust `#![no_std]` · WASM · TypeScript | **24 KB** `.wasm` | MIT | Pure-Rust, zero-allocation physical modeling (`PluckedString`, `BowedString`) and partitioned convolution (`Convolver`) with native `cargo test` ↔ `wasm32` parity. |
| [**`daw-interchange`**](https://github.com/dawgy-studio/daw-interchange) | TypeScript · Browser & Node | 10+ DAW formats | MIT | Zero-dependency project interchange for Ableton Live `.als`, FL Studio `.flp`, REAPER `.rpp`, DAWproject, Logic Pro, LMMS, Ardour, MIDI, and stems ZIPs — with honest missing-media and plug-in reports. |

## Move a DAW Project into Studio

Read the [DAW interchange guide](https://daw.gy/dawproject-reaper) to bring an Ableton Live, FL Studio, REAPER, Logic Pro, LMMS, or DAWproject session into [DAWgy Studio](https://studio.daw.gy), or inspect a BandLab, Soundtrap, or Suno stem ZIP. Everything runs locally in the browser with no upload, and the [DAW Project Converter](https://studio.daw.gy/tools/daw-converter) is free to try.

## Connect an AI Agent to DAWgy Studio

Point Claude Code, Claude Desktop, OpenAI Codex, Cursor, or any Streamable HTTP MCP client at our hosted endpoint:

```json
{
  "mcpServers": {
    "dawgy": {
      "url": "https://mcp.daw.gy"
    }
  }
}
```

Authenticate via OAuth 2.1 (PKCE) or a project-scoped `dwg_...` bearer key. See [**`dawgy-mcp`**](https://github.com/dawgy-studio/dawgy-mcp) for client-specific configs, full JSON tool schemas, the installable `dawgy-producer` Agent Skill, and runnable scripts.

## Engineering Principles

- **Real-time safe audio threads:** Our Rust/WASM DSP cores compile with `#![no_std]`, zero external crates, and zero heap allocations inside `process` loops — running deterministically inside browser `AudioWorklet` threads and offline render harnesses.
- **Editable music, not black-box renders:** Every AI edit — whether from the docked Studio sidepanel or an external MCP client — operates on real MIDI clips, instruments, mixer channels, automation, and transactional undo history.
- **Open, portable formats:** Free full-resolution 16/24/32f WAV, FLAC, MIDI, REAPER `.rpp`, `.dawproject`, and universal stems ZIP export with zero project lock-in.

## Contact & Security

- Website: [daw.gy](https://daw.gy) · Studio: [studio.daw.gy](https://studio.daw.gy)
- General & partnerships: `hello@daw.gy`
- Security disclosures: see [SECURITY.md](../SECURITY.md)
