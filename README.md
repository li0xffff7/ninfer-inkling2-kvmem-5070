# Inkling 2 Mini 512K · NInfer 优化补丁

一张 **12 GB 笔记本显卡**，能把 26B 参数的多模态 MoE 模型推到多远？

这份基于 [NInfer-all](https://github.com/iamwavecut/ninfer-all/commit/603a99caeeb7a258bf02fc5f029fb808bf01625c) 的优化补丁，把 [Inkling 2 Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)（26.4B 总参数、3.4B 激活参数，三遍循环等效 5.4B）塞进了一张 **RTX 5070 Laptop（12 GiB）**，跑通了 **512K KVMem 长上下文**，支持本地看图、进程内跨轮缓存复用和可选的 n-gram 草稿加速，直接兼容 OpenAI `/v1/chat/completions` 接口与本地 DSH 客户端。

> 仓库只包含 [完整引擎补丁](inkling-engine-vs-upstream.patch)、测速与游戏实测证据，以及一份可选的 [DSH provider 配置示例](examples/dsh/dsh-inkling-provider.example.yml)；不含模型权重、预编译可执行文件或 DLL。

---

## 先看实测性能

所有主表和长文测速均在 **Windows 11 · RTX 5070 Laptop（12 GiB，cc 12.0，36 SM）· Core Ultra 9 290HX Plus · 32 GB 内存 · NVIDIA 驱动 616.56** 上单卡单请求实测，使用 [ISTA-DASLab GSQ-RCO IQ3_XXS](https://huggingface.co/ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF/blob/f0da1097633dd7c2f5733e4077cff861be122245/Inkling-2-Mini-GSQ-RCO-IQ3_XXS.gguf) 文本权重与 [ggml-org Q8_0 视觉投影](https://huggingface.co/ggml-org/Inkling-2-Mini-GGUF/blob/main/mmproj-Inkling-2-Mini-Q8_0.gguf)。

- **128 Ki 冷输入（关草稿）**：NInfer 解码稳在 **67.0 tok/s**，预填充 **1,019.4 tok/s**；同机同输入下，同份 GGUF 在 llama.cpp 为 17.3 tok/s、Strata 为 7.0 tok/s，Strata 原生 SQ-10 为 8.0 tok/s（各引擎对长历史的处理策略不同，见下方对照说明）。
- **512 Ki 近满窗冷跑（开 n-gram 8/3）**：实算 **522,167 token**，首 token 用时 **606.0 秒**，整轮平均预填充 **862.0 tok/s**，显存峰值 11,777 MiB。
- **代码生成（开 n-gram 8/3）**：16 Ki / 64 Ki / 128 Ki 三档实测生成速度 **85.0 / 77.5 / 79.1 tok/s**，三份输出 14 项功能检查全部通过。
- **补充说明**：512 Ki 散文长跑生成 2,048 token 测得 96.9 tok/s，但正文重复片段较多（小写按空白分词后，1,037 个 8 词窗口中有 557 个重复，n-gram 956 次提议采纳了 919 次），不代表一般原创写作速度；日常纯写作可参考下方关闭草稿的 8 Ki 中文科普实测（**74.93 tok/s**）。

![Inkling 2 Mini 的长上下文预填充、任务生成速度与同机引擎对照](docs/benchmarks/inkling-speeds.png)

[查看完整任务速度表、512 Ki 逐窗原始 CSV 与统计口径](docs/benchmarks/README.md)

---

## 真实落地：本地 DSH 从零写两款可玩游戏

光跑分不够直观，我们直接用同一套本地发布构建（256 Ki 窗口、`xhigh` 思考、n-gram 8/3、关联网/关远程模型/关 shell，仅开本地文件工具），在 DSH 里从两个空目录各跑了一次真实开发，两案均自然完成并通过独立浏览器离线试玩：

| 游戏 | 开发耗时 | 请求数 | 首请求 TTFT | 加权预填充 | 加权解码 | 提示缓存命中 | 最大单次输入 |
|---|---:|---:|---:|---:|---:|---:|---:|
| 扫雷 | **8 分 27 秒** | 12 | 2.15 秒 | 906.0 tok/s | 77.0 tok/s | **87.94%** | 49,635 token |
| 俄罗斯方块 | **72 分 23 秒** | 65 | 2.03 秒 | 906.9 tok/s | 85.6 tok/s | **72.80%** | 109,903 token |

<table>
  <tr>
    <td align="center" width="50%">
      <a href="examples/games/minesweeper/preview.png"><img src="examples/games/minesweeper/preview.png" alt="中文扫雷试玩截图" width="100%"></a><br>
      <strong>扫雷</strong>（8 分 27 秒完工 · 胜负/插旗/重开与 43 个邻雷数全过）<br>
      <a href="examples/games/minesweeper/index.html">查看成品 HTML</a>
    </td>
    <td align="center" width="50%">
      <a href="examples/games/tetris/preview.png"><img src="examples/games/tetris/preview.png" alt="中文俄罗斯方块试玩截图" width="100%"></a><br>
      <strong>俄罗斯方块</strong>（72 分 23 秒完工 · 消行计分 163→295 / 暂停 / 终局重开全过）<br>
      <a href="examples/games/tetris/index.html">查看成品 HTML</a>
    </td>
  </tr>
</table>

**实话实说，俄罗斯方块为什么花了 72 分钟？**  
不是推理慢，而是卡在了模型反复调用 `write` 工具：前 5 次写入都漏传了必填参数 `file_path`，合计白白生成了 **154,770 个 token**（占整案总输出的 **55.7%**），直到第 6 次才传齐参数成功落盘。第一次漏传时输入才 **2,476 token**，另一次零缓存命中时也同样复现；源码核查也确认 NInfer 的 Inkling JSON 工具解析链路不会丢字段（非 `strict` 工具声明下按规范透传模型原始 JSON），因此属于模型自身调用习惯问题，而非长上下文或 KVMem 选页导致。

[查看游戏成品说明、完整试玩记录与 77 条逐请求计时 CSV](examples/games/README.md)

---

## 同机对照 · NInfer、Strata 与 llama.cpp

在同一台笔记本上依次运行四种配置：模型预加载完成、单请求、完全相同的原始 token ID、贪心解码、零提示缓存命中，**n-gram、DSpark 及其他推测解码全部关闭**。每格为单次实测的 `预填充 / 生成` 速度（单位 `tok/s`）。

参考版本：[Strata v0.2.22](https://github.com/Niko1221/Strata/releases/tag/v0.2.22) · [SQ-10 权重](https://huggingface.co/strata-engine/Inkling-2-Mini-Strata/tree/5623ceb47d7a01db827460ce1c23e7818a75661b) · [llama.cpp b12675](https://github.com/ggml-org/llama.cpp/tree/c212d25ad)

| 冷输入 | NInfer · ISTA | Strata · ISTA GGUF | Strata · 原生 SQ-10 | llama.cpp · ISTA |
|---|---:|---:|---:|---:|
| 384 token | 941.6 / 84.53 | 339.0 / 31.58 | 1,200.8 / 44.24 | 574.2 / 56.62 |
| 8,192 token | 1,317.5 / 75.51 | 401.4 / 31.44 | 1,299.0 / 43.95 | 518.3 / 52.62 |
| 32,768 token | 1,115.4 / 68.36 | 371.3 / 23.23 | 1,043.2 / 28.40 | 363.5 / 45.87 |
| 131,072 token | **1,019.4 / 66.98** | 258.7 / 6.96 | 445.1 / 8.04 | 124.7 / 17.33 |
| 8,192 token 中文 | 1,213.0 / 74.93 | 406.9 / 32.41 | 1,228.8 / 35.51 | 490.0 / 52.48 |

> 对比透明说明：
> - **固定续写（前四行）**使用重复合成档案底稿并要求持续输出 `maple`（前三档生成 192 token，128 Ki 档 128 token），四种配置输出 token ID 完全一致；**8 Ki 中文题**要求续写「月亮错觉」科普文（256 token），各配置输出不同。
> - **NInfer · ISTA**：转换后的 `.ninfer` 工件，专家全驻显存，分块 768，上限 524,288；8 次全注意力采用 `rk4v4` 归档与 12,288 开头 / 18,432 召回 / 4,096 近期预算选页。
> - **Strata（官方 CUDA 13 Inkling 0.1.69）**：512 分块、K8V4 与自动 KV 卸载（短档上限 33,792，128 Ki 档单独开 132,096）；加载时 ISTA GGUF 有 22/24 层专家重编码为 SF4（显存 1,451 / 主存 1,621 个），SQ-10 为显存 2,603 / 主存 469 个；128 Ki 档全局 KV 容量分别为 ISTA 显存 19,200 / 主存 112,896、SQ-10 显存 16,128 / 主存 115,968。[Strata CUDA 加载实现](https://github.com/Niko1221/Strata/blob/b28ca95e3e6847f2d5e317994f253b66716deeaa/engine/src/inkling2/cuda/ink_runner.cuh#L1037-L1054)
> - **llama.cpp · ISTA**：直读同一 GGUF，FlashAttention、K/V 均为 `q4_0`、`-b 2048 -ub 128`，上下文上限 33,792 / 132,096，`--fit on --fit-target 640 --load-mode none`。
> - **核心差异**：Strata 对显存+主存全部 KV 做注意力，llama.cpp 走原版全量注意力，NInfer 在历史超出预算时仅对选中页做近似历史注意力。存储布局、批次形态与历史计算量都会直接影响速度，请结合场景看待。
> - **补充 DSpark A/B（SQ-10，同一 8 Ki 中文题）**：K8V4 自动卸载下，关 / 开 DSpark 生成速度为 35.5 / 27.6 tok/s（采纳 44/172）；改用短窗 GPU FP8 KV + 固定 6.35 GiB 专家池时为 36.2 / 32.6 tok/s（采纳 25/137）。

---

## 这份补丁做了什么 & 关键数值验收

如果不想看长篇实现细节，核心改动可以概括为 6 件事（详细算法见 [docs/optimization.md](docs/optimization.md)）：

1. **单卡 512K KVMem 近似历史注意力**：Inkling 2 的 48 次循环层里，40 次滑动窗口保留原 F16 环，8 次全注意力按 256 token/页用 `rk4v4` 归档进系统内存；推理时显存只留「开头驻留页 + 近期窗口 + 按词频与罕见三元组召回的历史页」。
2. **进程内跨轮 KVMem 检查点**：同一会话携带 `prompt_cache_key` 时，把查询绑定前的稳定分块状态留在内存里，多轮续聊（含已编码图像前缀）直接复用，只算新增部分。
3. **初始预填充合批 + MXFP4 专家直读**：首次 KV 页溢出前合并 256-token 步长（当前上限 768），同时保持原有 256 逻辑远场边界；转换器直接保留原始 MXFP4 专家块，不再展开成 Q8_0。
4. **单 token IQ2_S 8-warp 融合解码**：把单专家的 gate/up 投影、BF16 舍入 SiTU 与 Q8_1 激活量化融进一个 CUDA 核，省掉中间 FP32 写回与核函数启动。
5. **ISTA 混合精度专家向量解码**：对 BF16 embedding / 相对位置投影与 GGUF 专家混排的工件，短批（1–8 行）把 MoE 输入量化成 Q8_1 走驻显存向量核，解码吞吐从 **47.8 提升到 76.4–77.2 tok/s**（关闭 n-gram、约 8K 冷请求；335 步全词表分布平均 KL 散度 `0.001294`，4 次首选分叉均涉及一侧并列）。
6. **IQ4_NL 专家下投影 `async8` 调度**：针对 RTX 5070 Laptop 的满块路由，把下投影列 tile 拓宽至 32 并启用 8 字节异步暂存，预填充提速且**末位置全词表 logits 逐位一致**（另有 9 组独立下投影、30,905,856 个 FP32 输出逐位一致）：

| 冷输入（均开混合专家向量、关 n-gram、零复用） | 预填充分块 | 预填充速度：原调度 → `async8`（tok/s） |
|---|---:|---:|
| 约 8K token | 768 | 1,168.74 → 1,308.48 / 1,301.11（两次复测，生成 77.38 → 76.23 / 76.07） |
| 32,768 token | 768 | 892 → 1,058（36.733 → 30.963 秒） |
| 约 8K token | 256 | 约 871 → 1,069 |

> **验收构建记录**：本文速度表与游戏实测来自 Windows 构建 `f2d1dbcb46cf395274a53b05a80550d1c3a1ab5df249c4896c549696dbfe152c`；最终补丁的视觉预算修复使用构建 `36b4b1b2d63758b52ca9ff2889c28b4afd26ea6500c61596ea6000480a2875b1` 验收（[视觉验收说明](docs/optimization.md#提示词-n-gram-草稿和视觉懒加载)）。

### 使用前要知道的边界

- **512K 是近似历史注意力**：历史超过 `sink + retrieve + recent`（默认发布档 12,288 + 18,432 + 4,096）后，未召回的旧页不参与注意力计算，漏召回关键历史会影响回答；524,288 为输入与输出共用上限。
- **单卡单序列**：KVMem 模式要求单 GPU、单并发、全专家驻显存与 `rk4v4`，启动时会拒绝 DSpark 和 DSpine。
- **硬件特化范围**：预填充 32 列专家分块、`NINFER_INKLING_PREFILL_ASYNC_MXFP4=1` 与 `NINFER_INKLING_IQ4NL_DOWN`（`tile32`/`async8`/`async4`）当前仅对 **cc 12.0 且恰好 36 SM** 的显卡（即 RTX 5070 Laptop）触发；其他显卡自动安全回退通用路径。
- **n-gram 草稿适用条件**：仅对常规文本生成生效；带图、受约束生成和配置禁词的请求自动走普通解码。
- **视觉懒加载**：文本请求期间仅保留少量常驻显存，真正编码图片时才按需分配临时缓冲与视觉塔资源，编码完成后释放。

---

## 上手复现：打补丁、构建与转换模型

### 1. 应用补丁并构建

拉取干净的 NInfer-all 仓库，切到基线提交 `603a99caeeb7a258bf02fc5f029fb808bf01625c` 后打补丁（替换成你的本地补丁路径）：

```powershell
git switch --detach 603a99caeeb7a258bf02fc5f029fb808bf01625c
git apply --check 'C:\path\to\inkling-engine-vs-upstream.patch'
git apply 'C:\path\to\inkling-engine-vs-upstream.patch'
```

在已初始化 MSVC x64 环境的 PowerShell 中构建（参考环境：**Windows 11、MSVC 19.44、CUDA 13.5.37、CMake 4.4.3、Ninja 1.13.2**）。先通过 vcpkg 安装依赖并确认 `$env:CUDA_PATH`；非 `120a` 显卡请按 [上游 Windows 构建指南](https://github.com/iamwavecut/ninfer-all/blob/603a99caeeb7a258bf02fc5f029fb808bf01625c/docs/build-windows.md) 调整 `-DCMAKE_CUDA_ARCHITECTURES`：

```powershell
vcpkg install --triplet x64-windows
cmake -S . -B build-windows -G Ninja -DCMAKE_BUILD_TYPE=Release `
  -DCMAKE_CUDA_ARCHITECTURES=120a "-DCMAKE_CUDA_COMPILER=$env:CUDA_PATH/bin/nvcc.exe" `
  "-DNINFER_VCPKG_TREE=$PWD/vcpkg_installed/x64-windows" -DNINFER_DIRECTSTORAGE=OFF
cmake --build build-windows --target ninfer-serve --parallel
```

> 旧版补丁曾在 WSL2 Ubuntu x86-64 完成编译、`ninfer-serve --help` 与选页/调度 CPU 单测；当前最终补丁的真机 GPU 验收在 Windows 完成，Linux 全量 CUDA 干净构建待复现。

### 2. 转换模型（text + vision 一体工件）

准备 [Inkling 2 Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) 的配置文件目录 `./models/hf-inkling2-mini`（`config.json`、`tokenizer.json`、`tokenizer_config.json`、`chat_template.jinja`、`generation_config.json`），下载主 GGUF 与视觉 mmproj 后在源码根目录转换：

- [GSQ-RCO IQ3_XXS 主模型 GGUF（ISTA-DASLab）](https://huggingface.co/ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF/blob/f0da1097633dd7c2f5733e4077cff861be122245/Inkling-2-Mini-GSQ-RCO-IQ3_XXS.gguf)
- [Q8_0 视觉投影 mmproj（ggml-org）](https://huggingface.co/ggml-org/Inkling-2-Mini-GGUF/blob/main/mmproj-Inkling-2-Mini-Q8_0.gguf)
- [上游转换说明](https://github.com/iamwavecut/ninfer-all/blob/603a99caeeb7a258bf02fc5f029fb808bf01625c/docs/inkling2.md#converting) · [转换入口](https://github.com/iamwavecut/ninfer-all/blob/603a99caeeb7a258bf02fc5f029fb808bf01625c/tools/convert/__main__.py)

```powershell
python -m tools.convert --model ./models/hf-inkling2-mini --recipe inkling2_gguf `
  --source gguf=./models/Inkling-2-Mini-GSQ-RCO-IQ3_XXS.gguf `
  --source vision=./models/mmproj-Inkling-2-Mini-Q8_0.gguf `
  --components text,vision --name Inkling-2-Mini-ISTA-IQ3_XXS `
  --out ./models/Inkling-2-Mini-ISTA-IQ3_XXS-vision-Q8_0.ninfer --device cpu
```

---

## 启动 512K 服务与接入客户端

### 启动命令（PowerShell）

```powershell
$env:PATH = (Join-Path $env:CUDA_PATH 'bin/x64') + ';' + (Join-Path $env:CUDA_PATH 'bin') + ';' + $env:PATH
$env:NINFER_INKLING_KVMEM = '1'
$env:NINFER_INKLING_KVMEM_TURN_CACHE = '1'
$env:NINFER_INKLING_KVMEM_RARE_PHRASES = '1'
$env:NINFER_KV_WINDOW = '4096'
$env:NINFER_KV_SINK = '12288'
$env:NINFER_KV_RETRIEVE = '18432'
$env:NINFER_INKLING_HOST_KV_MIB = '5120'
$env:NINFER_INKLING_VISION_LAZY = '1'
$env:NINFER_INKLING_PREFILL_MERGE_INITIAL = '3'
$env:NINFER_INKLING_PREFILL_MATCH_KV = '1'
$env:NINFER_INKLING_PREFILL_MATCH_F32 = '1'
$env:NINFER_INKLING_PREFILL_ASYNC_MXFP4 = '1'
$env:NINFER_INKLING_DECODE_FUSED_GATE_UP = '8'
$env:NINFER_INKLING_MIXED_EXPERT_VECTOR = '1'
$env:NINFER_INKLING_IQ4NL_DOWN = 'async8'

& ./build-windows/apps/ninfer-serve.exe ./models/Inkling-2-Mini-ISTA-IQ3_XXS-vision-Q8_0.ninfer `
  --model-id inkling2-gsq-kvmem --host 127.0.0.1 --port 18966 `
  --max-context 524288 --max-concurrency 1 --kv-dtype rk4v4 `
  --expert-residency device --spec none --device-profile off --cuda-graph-allowance-mib 24 `
  --lookup-ngram 8 --draft-tokens 3 --prefill-chunk 768 --wddm-evictable-budget --vision --vision-residency overlay `
  --vision-max-merged 4096 --no-prefix-reuse
```

**几个容易踩坑的参数顺手提醒一下：**
- **`--no-prefix-reuse` 必须配 `NINFER_INKLING_KVMEM_TURN_CACHE=1`**：通用前缀缓存与 KVMem 互斥，关掉前者改由后者单独管理进程内跨轮检查点。
- **跨轮检查点只在内存里**：重启服务后需重新冷填充；若请求在运行中途被取消（比如前端点了停止），引擎会保守清掉该槽位的检查点，下一轮重新预填充。
- **确认快路已生效**：日志出现 `Inkling mixed BF16: device GGUF expert vector enabled` 即代表混合专家向量路径已开启（1–8 行生效）；移除 `NINFER_INKLING_MIXED_EXPERT_VECTOR` 或 `NINFER_INKLING_IQ4NL_DOWN` 可随时退回基线调度。
- **关闭 n-gram 草稿**：删掉 `--lookup-ngram 8 --draft-tokens 3`，保留 `--spec none` 即可。
- **KVMem 页预算**：开头驻留 12,288 token 足以保住长系统提示与工具声明；中段召回 18,432，近期滑动 4,096。

### 接入客户端

- **任意 OpenAI 兼容客户端**：Base URL 填 `http://127.0.0.1:18966/v1`，模型 ID 填 `inkling2-gsq-kvmem`，接口 `POST /v1/chat/completions`。想在多轮对话命中进程内跨轮缓存，在请求 JSON 顶层传稳定的非敏感 `prompt_cache_key`（不同会话分开；如接入多用户网关，请由网关鉴权并按账号隔离键空间）。
- **DSH 桌面端**：将 [dsh-inkling-provider.example.yml](examples/dsh/dsh-inkling-provider.example.yml) 合并进桌面 profile 的 `cordis.patch.yml` 的 `llm-pi-ai / config / providers` 下，在启动环境设置 `INKLING_LOCAL_API_KEY`（本机无鉴权填任意非空占位即可），选择 `local-inkling / inkling2-gsq-kvmem`。已在 DSH + `@deepseek-ai/dsh-llm-pi-ai` `0.2.1-alpha.1` + `@earendil-works/pi-ai` `0.87.1` 上验证通过（单请求最大输出 `maxTokens` 配为 131,072，与 524,288 上下文共用总窗口）。

---

<details>
<summary><strong>可选诊断与实验开关（常规使用无需设置）</strong></summary>

以下环境变量在 Release 构建中可用，示例启动脚本默认关闭；开启后导出文件可能较大且会增加同步开销：

- `NINFER_INKLING_AUDIT_LOGITS=<path>`：追加写出普通生成请求前 32 个输出位置采样前 BF16 全词表 logits（完整采集需单槽位 + `--spec none`）。
- `NINFER_INKLING_TENSOR_AUDIT=<path>`：在符合条件的非分支预填充中写出单个位置的中间张量（命中时覆盖目标文件）；`NINFER_INKLING_TENSOR_AUDIT_POS` 指定从 0 开始的位置，默认 `1023`。
- `NINFER_INKLING_KVMEM_TRACE=1`：向 stderr 打印选页召回 ID 与跨轮检查点匹配信息。
- `NINFER_INKLING_KVMEM_AUDIT_PAGES`：接收最多 8 个逗号分隔的逻辑页号，逐字节核对主机归档与 GPU 召回。
- `NINFER_INKLING_KV_COPY_REUSE`：KVMem 页拷贝的 A/B 实验开关；**设任何值（包括 `0`）都会启用**，移除该变量才恢复默认。

</details>

---

## 许可与致谢

- **引擎基座与许可**：本补丁基于 [NInfer-all](https://github.com/iamwavecut/ninfer-all)（源自 [Neroued/NInfer](https://github.com/Neroued/ninfer)），沿用 **Apache-2.0** 许可；涉及的 `third_party/ggml-quants` 文件沿用其 **MIT** 许可；模型权重、量化工件及第三方依赖适用各自来源许可。
- **特别致谢**：感谢 **沈三殊**（[1314521gjy](https://github.com/1314521gjy)）开源的 [ninfer-fusion-kvmem](https://github.com/1314521gjy/ninfer-fusion-kvmem)，本补丁针对 Inkling 2 Mini 的 512K KVMem 适配与本地部署优化正是在其 NInfer + KVMem 方案基础上延伸改进而来。

[Apache-2.0 许可原文](LICENSE) · [ggml-quants MIT 许可及版权声明](licenses/ggml-quants-MIT.txt) · [算法与优化说明](docs/optimization.md) · [测速记录](docs/benchmarks/README.md) · [游戏实测](examples/games/README.md)
