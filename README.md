<a id="readme-top"></a>

<div align="center">

<h1 align="center">Project Maya на 2×RTX 3090: Hy4-flash Uncensored без P2P и DeepSeek-V4.1-Flash-1214 AtomicChat</h1>

<p align="center">
  Форк <a href="https://github.com/alesha-pro/project-maya/tree/hy4-flash">alesha-pro/project-maya</a> на пару RTX 3090.
  Ветка по умолчанию: 220B MoE Tencent Hy4-flash, 262144 контекста, vision, MTP и abliteration-вектор на двух картах, даже если чипсет не умеет P2P.
  Ветка <code>atomicchat-q3-engram</code>: DeepSeek-V4.1-Flash-1214 Uncensored (AtomicChat IQ2_XXS + Q3_K Engram) на тех же двух 3090.
  <br />
  <br />
  <a href="https://github.com/alesha-pro/project-maya/pull/2"><strong>Pull Request »</strong></a> ·
  <a href="https://huggingface.co/alesha-pro/Hy4-flash-Uncensored-GGUF"><strong>Веса на Hugging Face</strong></a> ·
  <a href="docs/HY4-FLASH.md"><strong>Upstream-гид</strong></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Linux_x86__64-0A66C2?style=for-the-badge" alt="Platform" />
  <img src="https://img.shields.io/badge/GPU-2x_RTX_3090-76B900?style=for-the-badge" alt="GPU" />
  <img src="https://img.shields.io/badge/Context-262144-8b5cf6?style=for-the-badge" alt="Context" />
  <img src="https://img.shields.io/badge/Transport-host--mapped-f59e0b?style=for-the-badge" alt="Transport" />
  <img src="https://img.shields.io/badge/License-Tencent_Hy-blue?style=for-the-badge" alt="License" />
</p>

</div>

<details open>
<summary><b>📑 Содержание</b></summary>

- [📖 О проекте](#-о-проекте)
- [🧬 DeepSeek-V4.1-Flash-1214 AtomicChat (Q3_K Engram) на 2×RTX 3090](#-deepseek-v41-flash-1214-atomicchat-q3_k-engram-на-2rtx-3090)
- [⚡ Qwen4-35B-A3B: split-температура thinking/answer](#-qwen4-35b-a3b-split-температура-thinkinganswer)
- [🧩 Что даёт патч](#-что-даёт-патч)
- [⚙️ Как работает транспорт](#-как-работает-транспорт)
- [🚀 Быстрый старт](#-быстрый-старт)
- [📊 Замеры](#-замеры)
- [⚠️ Ограничения](#-ограничения)
- [🔗 Ссылки](#-ссылки)
- [🙏 Благодарности и лицензия](#-благодарности-и-лицензия)

</details>

## 📖 О проекте

> **Две RTX 3090 на плате, где P2P не поддерживается, всё равно дают tensor parallel: обмен активациями идёт через host-mapped память по PCIe, а не через peer-доступ к VRAM.**

**Проверено на:** Ubuntu, 2×RTX 3090, Xeon E5-2696 v4, 126 ГБ DDR4-2400, IQ2_XXS trunk, 262144 контекста, Engram на NVMe, thinking off.

Это форк `alesha-pro/project-maya` (ветка `hy4-flash`) с локальным патчем. Upstream требует P2P для двух карт и на чипсетах с `CNS (Chipset not supported)` падает с `no P2P between GPUs 0 and 1`. Патч оставляет машины с P2P на прежнем device-пути, а без P2P переключает обмен на host-mapped буферы. PR: [#2](https://github.com/alesha-pro/project-maya/pull/2).

Ветка по умолчанию `bezooom/readme` содержит патч, этот README и upstream-коммит
[`4c7cc48b`](https://github.com/alesha-pro/project-maya/commit/4c7cc48b) (fallback Engram в writable pinned RAM,
когда read-only host pinning не поддерживается).

## 🧬 DeepSeek-V4.1-Flash-1214 AtomicChat (Q3_K Engram) на 2×RTX 3090

Форк также делался под DeepSeek-V4.1-Flash-1214 Uncensored (AtomicChat GSQ-RCO, IQ2_XXS experts + Q3_K Engram)
на двух RTX 3090. Профиль живёт в отдельной ветке [`atomicchat-q3-engram`](https://github.com/Bezooom/project-maya/tree/atomicchat-q3-engram)
(`b19fbdc`, база upstream v1.2.19), в ветке по умолчанию `bezooom/readme` его нет: движок и упаковщик в этой ветке
читают ggml Q3_K Engram, в setup и `tools/ds4/download_1214.json` добавлен профиль
`1214-atomicchat-iq2_xxs-q3_k` (text-only, без DSpark-драфтера).

| Параметр | Значение |
| --- | --- |
| Модель | DeepSeek-V4.1-Flash-1214 Uncensored, AtomicChat GSQ-RCO GGUF: IQ2_XXS experts + Q3_K Engram, 222,9 ГБ (7 шардов) |
| Железо | 2×RTX 3090 24 ГБ, 126 ГБ DDR4, NVMe; ~44,7 ГБ весов/экспертов/кэшей на GPU (21,7 + 23,1 ГБ), 10 920 экспертов (93,9 ГБ) в RAM CPU-лейна, 22 потока |
| Контекст | 262144, `--vision off` |
| Сборка | `maya-ds4` с nvcc 12.4.131 + g++-13.4 |

Запуск:

```bash
git clone -b atomicchat-q3-engram https://github.com/Bezooom/project-maya
cd project-maya
./maya.sh
```

В setup выбрать DeepSeek V4.1 1214 и квант **AtomicChat IQ2_XXS (Q3_K Engram)** (ключ `1214-atomicchat-iq2_xxs-q3_k`);
setup соберёт `maya-ds4`. Конфиг `maya-deepseek-1214-atomicchat-iq2_xxs-q3_k.json` и обёртка
`run-maya-deepseek-1214-atomicchat-iq2_xxs-q3_k.sh` на стенде локальные и в репозиторий не входят: на чистом клоне
запуск через `./maya.sh` или свой конфиг. На стенде сервер слушает `http://127.0.0.1:18081/` (порт задаётся
`--port`; OpenAI/Anthropic API, контекст 262144).

## ⚡ Qwen4-35B-A3B: split-температура thinking/answer

Ветка [`qwen4-split-temp`](https://github.com/Bezooom/project-maya/tree/qwen4-split-temp) (последний коммит `a0eedf1`, база upstream `v1.2.19` / `b19fbdc`) добавляет в движок `maya-qwen4moe` раздельную температуру reasoning и answer. В ветке по умолчанию `bezooom/readme` кода патча нет: он лежит в ветке `qwen4-split-temp`.

- API принимает пару `thinking_temperature` / `answer_temperature` только вместе; переключение происходит на токене закрытия thinking, в speculative decode отложено до следующего verify-окна.
- В run-конфиге блок `sampling` поддерживает дефолты `thinking_temperature` и `answer_temperature`; в комплекте используются `0.9` / `0.6`.
- Проверенный профиль: 2×RTX 3090, `CTX=1048576`, `KV=q8`, MTP Q8; сборка `maya-qwen4moe` под sm_86.
- На флешке комплект лежит в `maya-qwen4/` (бинарник, Python-сервер, токенизатор, MTP, refusal direction, конфиг, лаунчер `start_maya.sh`); веса Qwen4 берутся из соседнего `../model/`.

Документация форка: [docs/QWEN4_SPLIT_TEMP.md](docs/QWEN4_SPLIT_TEMP.md) (API, конфиг, сборка, запуск на флешке, проверки и ограничения).

## 🧩 Что даёт патч

| Возможность | Состояние |
|---|---|
| 2 GPU без P2P (CNS), tensor parallel | работает |
| P2P-путь на машинах автора | сохранён, но здесь не перепроверялся |
| Uncensored-вектор (`HY4F_ABLATE`) | включён в конфиге |
| Engram `O_DIRECT` на 2 GPU | работает, таблица 63 ГБ остаётся на NVMe |
| 262144 контекста | работает |
| Сборка nvcc 12.4 + gcc-13 | исправлена: `xmmintrin.h` вместо `immintrin.h`; quickstart проверен с `g++-13` |

## ⚙️ Как работает транспорт

При загрузке движок проверяет `cudaDeviceCanAccessPeer` для каждой пары карт. Если P2P есть, остаются device-буферы, `cudaDeviceEnablePeerAccess` и peer-копии. Если нет, буферы и флаги обмена (`all-reduce`, attention combine, batch, decode) выделяются через `cudaHostAlloc(Mapped|Portable)`, и обе карты читают их по PCIe через UVA. Ядра уже используют `__threadfence_system()` и `volatile`-флаги, поэтому менять их не пришлось. Копии KV-мирроров при смене префикса идут через pinned host buffer.

```mermaid
flowchart LR
    A[GPU0 layers] -->|host-mapped wire buffer| B[GPU1 layers]
    B -->|all-reduce result| A
    A --> C[CPU lane: experts + Engram rows]
    B --> C
```

## 🚀 Быстрый старт

```bash
git clone https://github.com/Bezooom/project-maya
cd project-maya

cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DSTRATA_ENABLE_CUDA=ON \
  -DCMAKE_CUDA_ARCHITECTURES=86 -DCMAKE_CUDA_COMPILER=/usr/bin/nvcc \
  -DCMAKE_C_COMPILER=gcc-13 -DCMAKE_CXX_COMPILER=g++-13 \
  -DCMAKE_CUDA_HOST_COMPILER=g++-13 -DSTRATA_BUILD_TESTS=OFF -DGGML_NATIVE=OFF
cmake --build build -j 22 --target maya-hy4f
```

Ветка по умолчанию - `bezooom/readme` (патч + README + upstream-коммит `4c7cc48b`). Компилятор `g++-13`
проверен на стенде; если в системе нет `g++-12`, не подставлять его в `CMAKE_*_COMPILER`.

Веса: IQ2_XXS набор (trunk 51 ГБ + Engram 63 ГБ), `mmproj`, вектор и `routing-profile.txt` из [alesha-pro/Hy4-flash-Uncensored-GGUF](https://huggingface.co/alesha-pro/Hy4-flash-Uncensored-GGUF). Конфиг в репозитории: `docs/hy4-flash/hy4f-2gpu-iq2-nvme.json` (порт 18000); поправить в нём `exe`, `cwd` и пути к весам, затем запустить `python -m serve.server --engine maya --config docs/hy4-flash/hy4f-2gpu-iq2-nvme.json --host 127.0.0.1 --port 18000`.

На этом стенде используется корневой `hy4f-2gpu-iq2-nvme.json` с локальными путями и портом 18001: запуск и остановка обёрнуты в `~/start_hyf.sh` и `~/stop_ai.sh`, чат открывается на `http://127.0.0.1:18001/`.


## 📊 Замеры

### Hy4-flash Uncensored

2×RTX 3090, Xeon E5-2696 v4, 126 ГБ, IQ2_XXS, 262144 контекста, Engram на NVMe, thinking off:

| Прогон | tok/s |
|---|---:|
| первый ответ | 54.6 до 65.2 |
| прогретый | 79.5 |
| прогретый | 87.3 |
| прогретый | 95.3 |
| прогретый | 100.0 |

RSS около 61 ГиБ, VmSwap движка 344 МБ. Для сравнения: тот же бинарник на одной карте даёт 26–40 tok/s.

### DeepSeek-V4.1-Flash-1214 AtomicChat (Q3_K Engram)

2×RTX 3090 24 ГБ, 126 ГБ DDR4, 22 потока CPU, контекст 262144, `--vision off`, снимок лога: 1019 ответов (2026-12-16/17):

| Метрика | Значение |
|---|---:|
| Декод, ответы ≥500 токенов (n=553) | 32,8 tok/s медиана (p10 30,0, p90 36,9) |
| Декод, длинные ответы ≥6000 токенов (n=74) | 34,9 tok/s медиана (p10 32,5, p90 36,3) |
| Холодный prefill, 20–40k токенов (n=13) | 790 tok/s медиана |
| Холодный prefill, 40–80k токенов (n=90) | 870 tok/s медиана |
| Холодный prefill, >80k токенов (n=49) | 939 tok/s медиана; 199 487 токенов за 241,8 с (825 tok/s), 189 632 за 188,0 с (1009 tok/s) |
| Prefix cache, 260 064 токена | 260 063 из кэша + 1 новый токен за 64 мс |
| Prefix cache, 226 707 токенов | 226 706 из кэша + 1 новый токен за 232 мс |
| Доля CPU-лейна экспертов | медиана 7,2%, p90 19,8%, max 57,3% |

## ⚠️ Ограничения

- Для Hy4-flash протестированы только две карты и IQ2_XXS; четыре GPU и Q3_K trunk не проверялись. DeepSeek-ветка использует Q3_K Engram (см. раздел выше).
- Host-транспорт добавляет задержку PCIe; на машине с рабочим P2P должен оставаться device-путь.
- Длинный prefill Hy4-flash (десятки тысяч токенов) не замерялся; замеры DeepSeek-ветки до 260k токенов контекста есть в таблице выше.
- Engram direct читают оба шарда; общий кэш строк гасит повторное чтение.
- Это локальный патч, не upstream; поведение после merge может отличаться.

## 🔗 Ссылки

- PR: https://github.com/alesha-pro/project-maya/pull/2
- DeepSeek-ветка: https://github.com/Bezooom/project-maya/tree/atomicchat-q3-engram
- Upstream-гид: [docs/HY4-FLASH.md](docs/HY4-FLASH.md)
- Веса: https://huggingface.co/alesha-pro/Hy4-flash-Uncensored-GGUF
- Патч: `git diff 7d04c8d^..7d04c8d`

## 🙏 Благодарности и лицензия

Hy4-flash: Tencent. Q3_K: AngelSlim. IQ2 experts: AtomicChat. Движок и гид: [alesha-pro/project-maya](https://github.com/alesha-pro/project-maya), выросший из [Strata](https://github.com/Niko1221/Strata). Лицензия модели: [Tencent Hy License 1.0](https://huggingface.co/alesha-pro/Hy4-flash-Uncensored-GGUF/blob/main/LICENSE).
