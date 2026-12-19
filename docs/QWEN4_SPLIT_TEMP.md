# Qwen4 split thinking / answer temperature in Maya

Fork branch: [`Bezooom/project-maya:qwen4-split-temp`](https://github.com/Bezooom/project-maya/tree/qwen4-split-temp), based on upstream `mw00/project-maya` at commit `b19fbdc`.

This branch lets the Maya `qwen4moe` engine sample reasoning at one temperature and the final answer at another. It works both from the OpenAI-compatible request pair and from the Maya run config defaults.

## API

Send both fields together in an OpenAI-compatible chat request:

```json
{
  "thinking_temperature": 0.9,
  "answer_temperature": 0.6
}
```

- Both values must be supplied together; a single field without its pair is rejected (`400`, `thinking_temperature and answer_temperature must be given together`).
- The server validates their numeric type; run-config values are validated in `[0, 2]`.
- When thinking is enabled and the model emits its thinking-close token, the sampler switches from `thinking_temperature` to `answer_temperature` for the rest of the response.
- With `enable_thinking: false`, sampling starts at `answer_temperature`.
- A normal single-temperature request continues to work unchanged.

The server translates the pair into the engine `GEN` keys `think_temp` and `answer_temp`; both are required together by `src/qwen4moe/q4_serve.cpp`.

## Run-config defaults

The Maya run config's `sampling` block accepts the same pair:

```json
"sampling": {
  "temperature": 0.9,
  "thinking_temperature": 0.9,
  "answer_temperature": 0.6,
  "top_p": 0.95,
  "top_k": 20
}
```

`serve/server.py:sampling_defaults_from_config()` validates both values in `[0, 2]` and requires the pair. The values become defaults for requests that omit temperature; an explicit per-request pair overrides them. The portable bundle's `configs/maya-qwen4.json` uses `0.9 / 0.6` by default.

The `StrataEngine.sampling_keys()` path in `serve/server.py` (added by this fork's patch) emits `think_temp=` and `answer_temp=` on the engine request line for both the greedy (`temperature=0`) and sampled branches.

## Implementation points

- `serve/server.py`:
  - adds `thinking_temperature` / `answer_temperature` to `SAMPLING_TYPES`;
  - validates the pair in `check_request_sampling()`;
  - adds `think_temp` / `answer_temp` phase keys in `StrataEngine.sampling_keys()` for both greedy and sampled requests;
  - parses and validates the pair in `sampling_defaults_from_config()`.
- `src/qwen4moe/q4_serve.cpp`:
  - parses `think_temp` / `answer_temp` in `parse_gen()` and rejects a half-pair;
  - starts sampling at `think_temp` when a thinking-close token is present, otherwise at `answer_temp`;
  - switches the active sampler at the thinking close token in the regular decode path.
- `src/qwen4moe/q4_sampler.cpp` / `.h`:
  - adds `sampler::set_temperature(float)` to change temperature without clearing penalty history or reallocating the sampler workspace unnecessarily.
- `src/qwen4moe/q4_draft.cpp` / `.h`:
  - in speculative (`spec_decoder`) decode, records a pending switch in `write_token()` and applies it to both `s_` sampler and `q_smp_` at the start of the next `round()`. Changing the sampler inside a verify window would mix `p` and `q` from different temperatures.

## Build

Tested configuration: Linux, NVIDIA sm_86 (RTX 3090 / RTX 3060), CUDA 12.4 `nvcc`, Release.

```bash
git clone https://github.com/Bezooom/project-maya.git
cd project-maya
git checkout qwen4-split-temp
cmake -G Ninja -S . -B build \
  -DCMAKE_BUILD_TYPE=Release \
  -DMAYA_ENABLE_CUDA=ON \
  -DCMAKE_CUDA_ARCHITECTURES=86 \
  -DMAYA_NATIVE_EXPERTS=ON \
  -DMAYA_BUILD_TESTS=OFF \
  -DCMAKE_CUDA_COMPILER=/usr/bin/nvcc \
  -DMAYA_GGML_DIR=third_party/llama.cpp
cmake --build build --target maya-qwen4moe -j
```

The produced binary is `build/maya-qwen4moe`. The portable flash bundle uses the same binary as `maya-qwen4/bin/maya-qwen4moe` and links against CUDA 12 runtime; `maya-qwen4/lib/libcudart.so.12` is bundled alongside it.

## Portable flash bundle

On the Ventoy flash drive the bundle is in `maya-qwen4/`:

- `bin/maya-qwen4moe` - patched engine;
- `lib/libcudart.so.12` - bundled CUDA runtime;
- `maya.py`, `setup.py`, `serve/`, `tools/` - Python server and dashboard (uses system Python 3.10+; no `.venv` required);
- `models/tokenizer/` - Qwen4 tokenizer and chat template;
- `models/MTP/mtp-Qwen4-35B-A3B-20261207-Q8_0.gguf` - MTP drafter;
- `models/refusal-directions/Qwen4-35B-A3B-refusal-direction.gguf` - refusal direction for `--ablate`;
- `configs/maya-qwen4.json` - config template with split defaults;
- `start_maya.sh` - portable launcher;
- `docs/QWEN4_SPLIT_TEMP.md` - this document;
- `patches/maya-qwen4-split-temp.patch` - source diff against `b19fbdc`.

The Qwen4 weights are shared from the sibling `../model/` directory (`Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` and `-00002-of-00002.gguf`) instead of being duplicated in the Maya folder.

Launch:

```bash
cd /media/$USER/Ventoy/maya-qwen4
bash start_maya.sh
```

Defaults: `MODEL_DIR=../model`, `GPU=0,1`, `CTX=1048576`, `KV=q8`, `PORT=8080`. Overrides:

```bash
GPU=0 CTX=393216 PORT=8080 bash start_maya.sh
MODEL_DIR=/path/to/model bash start_maya.sh
bash start_maya.sh --status
bash start_maya.sh --stop
DRY_RUN=1 bash start_maya.sh   # render config and exit without starting
```

`start_maya.sh` renders `/tmp/maya-qwen4-<PORT>.json` from the template, sets `LD_LIBRARY_PATH` to `lib/`, sets `MAYA_SH=1` (so `maya.py` uses the system Python instead of looking for `.venv`/`maya.sh`), and starts the dashboard and API.

The first load from USB reads about 30 GB of weights and is slow. Copy the bundle and the sibling `model/` directory to a local SSD for regular work.

## Validation

- Config parser test: `sampling_defaults_from_config()` accepts the pair and returns `temperature`, `thinking_temperature`, `answer_temperature`; a config with only one field exits with a clear `must be given together` error.
- `start_maya.sh` `DRY_RUN=1` renders the pair into the config JSON.
- Live API check on the patched binary: a request with the pair is accepted; a request with only one of the two fields returns HTTP 400.
- The compiled binary was checked with `maya.py --check` and started the engine from the port-plus-bundle configuration.

## Limitations

- `--control-vector` is not built on the CUDA backend of `maya-qwen4moe`; only the refusal direction via `--ablate` is available (the bundle config sets `--ablate-default off`).
- Maya's Qwen4 engine does not implement LoRA; LoRA experiments were done with Seppia.
- The verified profile is 2x RTX 3090 24 GB at `CTX=1048576`, `KV=q8` with MTP Q8. A single RTX 3060 12 GB cannot hold Qwen4-35B-A3B UD-IQ4_XS entirely in VRAM; it needs a separate offload/quantization profile.
