# Rin companion (private, not published)

A private, local "brain" for **Rin**, an NPC companion in Project Zomboid (Build 42). A Python bridge (**RinBridge**) relays the mod's in-game chat to a local language model, **Gemma 4 E4B heretic (GGUF Q4_K_M) in Ollama**, and writes Rin's replies back through the mod's file bridge (`Zomboid/Lua/bridge/chat.txt`, `in.txt`, `out.txt`, `events.txt`). There is no injection and no game memory reading, and the bridge never edits game or mod files.

## What it does (from the code)

- **Persona:** prompt v4 makes Rin a survivor in Knox County, July 1993, who does not know she is in a game. Prompt v5 adds an inner life and a hidden tag line, used together with `rin_mind.py`.
- **Reply quality:** `rin_core.py` checks each reply for repetition, stock phrases, romance rules by relationship level, grammatical gender, role mix-ups and language. When a reply fails, it rerolls up to 2 times with a new seed.
- **Orders:** `rin_orders.py` sends a separate call to the same model, classifies the line by meaning and context, and accepts it only at confidence ≥ 0.75. It maps the label to a strict whitelist of mod commands. Forbidden commands can never be written.
- **Voice:** Silero `v5_5_ru` speaks each chunk at the same moment its speech bubble appears. Push-to-talk on mouse button X1 cuts her audio within about 20 ms. Speech input uses faster-whisper on CPU (`small`, with `turbo` as a fallback).
- **Danger and mind:** `rin_danger.py` makes her voice quieter and more nervous when zombies are near. `rin_mind.py` keeps code-owned relationship, mood, memories and promises.

## Run

`play_with_rin.bat` checks Ollama, loads the model into VRAM, then starts the bridge and the game. Other entry points are `start_rin_bridge.bat`, `start_rin_bridge_text.bat` (text only) and `python rin_bridge.py --dry-run <chat.txt> --dry-out <out.txt>`. The test scripts are `rin_orders_test.py`, `rin_mind_test.py` (`--offline` needs no model), `rin_core_test.py` and `bench_latency.py`.

## Status and limitations

- **Private, not published.** The original **Stay With Me** mod (Steam Workshop 3800989007) is third-party. It is **not included and not redistributed**. Its license forbids re-uploading code or modified copies, so this bridge stays a private local project.
- XTTS voice in the live game is **planned**. XTTS v2 is installed and benchmarked separately, but the bridge uses Silero.

Full trilingual guide (UA/EN/DE): [`DETAILED_GUIDE.md`](DETAILED_GUIDE.md) · [`DETAILED_GUIDE.docx`](DETAILED_GUIDE.docx)
