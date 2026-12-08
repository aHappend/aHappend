# Hi, I'm Sufeng Guo

Undergraduate at **Nanjing University** (VLSI Design & System Integration), graduating in 2027.

I work on **AI accelerator architecture, RISC-V systems, and hardware-software co-design** — connecting workload mapping and communication-aware scheduling with RTL implementation and reproducible verification.

[Personal website](https://ahappend.github.io/) · [Vulcan portfolio](https://ahappend.github.io/vulcan/) · [Public RTL Showcase](https://github.com/aHappend/vulcan-showcase)

## Education & Experience

- **Nanjing University** — VLSI Design & System Integration
- Campus locations: Nanjing (Year 1); Suzhou (Years 2–4)
- Expected graduation: 2027

| Period | Experience |
| --- | --- |
| **Sep–Dec 2026** | **Microsoft Research Asia (MSRA)** — Research Intern, Systems Research Group, Beijing. [Group website ↗](https://www.microsoft.com/en-us/research/group/systems-research-group-asia/) |
| **Jan–May 2027** | **Nanyang Technological University (NTU), Singapore** — Selected for an upcoming government-sponsored undergraduate exchange. [Program website ↗](https://www.ntu.edu.sg/education/student-exchanges/exchange-programmes/inbound-programmes) |

## Research & Engineering

**Methods:** DNN mapping, inter-layer scheduling, NoC and memory-system data movement. I contribute to [HyperCut](https://arxiv.org/abs/2608.19296) and maintain a [Crane reproduction lab](https://github.com/aHappend/Crane).

### Argus — team contributions

With **Argus AI Team**, I contribute to [Argus / Microsoft](https://github.com/microsoft/ArgusAgent) · [original project](https://github.com/lbx154/Argus), a persistent multi-agent runtime, its chip-design vertical, interfaces and evidence-driven evaluation.

### Vulcan — independent project

[Vulcan](https://ahappend.github.io/vulcan/) is my independent AI-native hardware engineering project, **not part of Argus AI Team**. It connects scoped RTL implementation, verification, independent review and reproducible delivery across **eight hardware families**, with SABLE and ten component IPs as supplementary projects. Functional simulation, static timing and design-specific board execution are reported separately.

**Vulcan 7 results (Dec 2026, board-measured on an Intel Arria 10 GX1150 with dual DDR4):**

- 11 natural-language hardware orders delivered to passing board runs — from MMIO kernels and DDR canaries to a W4G128 GEMV at 85.8% of the DDR bandwidth bound and an INT8 GEMM at 818.96 GOPS (99.97% of the 1,024-DSP array peak at 200 MHz).
- An agent-built Qwen3-0.6B decoder accelerator closed four-corner timing in the full device shell and reached a board-measured decode throughput of 90 tok/s at context 32 (62 tok/s at context 900), using 85% of the board's 34 GB/s DDR bandwidth; end-to-end correctness sign-off is in progress.

### Accelerators and RISC-V systems

| Family | Focus and public evidence |
| --- | --- |
| **[ACE-2](https://github.com/aHappend/ace-2) / [ACE-3 MP](https://github.com/aHappend/ace-3)** | W4A8 persistent RTL dialogue and native AWQ W4A16 research. ACE-2 has accepted two-turn, four-token-per-turn simulation with 24 retained K/V layers and zero mismatches. ACE-3 has verified G128 projection and bounded FP16-boundary blocks; full-regression, full-model and hardware acceptance remain open. |
| **ANVIL — [Q](https://github.com/aHappend/anvil-q) / [E](https://github.com/aHappend/anvil-e)** | Embeddings and quantized inference. Original E1–E3/Q1 retain bounded workload HIL; Q1 executes Q16.16 after binary16 storage conversion. QN1/EN1 now integrate native-model tops with numerical/smoke or contract checks, not end-to-end model acceptance. D1 has functional/STA records; D2 has initial numerical receipts. |
| **[HAMMER-V](https://github.com/aHappend/hammer-v)** | Five-stage RV64IM/RV64IMA research through privilege, caches and Sv39. **V4 reaches Linux 6.6.1 minimal user-space `/init` in Verilator RTL simulation**; V5 integrates core/SoC/top with scoped behavioral/synthesis checks. The V4 run ends in a PID 1 exit panic, not an interactive shell or FPGA Linux boot. |

ACE organization mirrors: [ACE-2](https://github.com/Argus-AiTeam/ace-2) · [ACE-3](https://github.com/Argus-AiTeam/ace-3).

### Reusable RTL and integration families

Generations stay within their families rather than being counted as fabricated chips:

| Family | Product lines |
| --- | --- |
| **RIVET** | [A — AES/GCM](https://github.com/aHappend/rivet-a) · [H — hashing and NTT/ML-DSA](https://github.com/aHappend/rivet-h); H4/H5 publish RTL, tests and reports, without raw public STA/board receipts. |
| **BILLET** | [T — FFT/IFFT](https://github.com/aHappend/billet-t) · [F — filtering and audio](https://github.com/aHappend/billet-f); F5 adds eight-microphone beamforming/NLMS RTL, without measured acoustic hardware-performance claims. |
| **[SWAGE-S](https://github.com/aHappend/swage-s)** | Imaging through bounded programmable detection; S4/S5 publish functional and positive 100 MHz post-fit timing records, not pretrained-model accuracy or board image-workload acceptance. |
| **BELLOWS — [L](https://github.com/aHappend/bellows-l) / [N](https://github.com/aHappend/bellows-n)** | Codec and networking RTL through L5/N5, including bounded Zstandard and custom MoE dispatch. L4 has positive STA; L5 synthesis timed out and N4/N5 retain hold violations. |
| **[CRUCIBLE-G](https://github.com/aHappend/crucible-g)** | Rasterization through bounded LBVH/ray queries and SVGF; G4/G5 have functional and positive 100 MHz STA records, not hardware-rendered FPS measurements. |
| **[FURNACE-X](https://github.com/aHappend/furnace-x)** | Heterogeneous integration through X4, including CPU/MMIO behavioral checks. Shared telemetry is not per-SoC board or Linux acceptance. The old networking line moved to BELLOWS-N and is not counted twice. |

**Evidence snapshot: November 3, 2026, 22:52 UTC+8.** Q4, N4/N5 and X3 retain negative hold slack despite `passed` labels. Shared SoftReg vector/telemetry records do not bind every named design to its own bitstream or CPU boot trace. See the [portfolio's source and evidence notes](https://ahappend.github.io/vulcan/) and the [pinned V4 Linux log](https://github.com/aHappend/hammer-v/blob/5f7c704b32792158930edf9912cf8fe117f6656b/chips/hammer_v4/evidence/uart_linux_boot.log); publication is not blanket hardware signoff.

[SABLE](https://github.com/aHappend/sable) explores four-stream reliable message transport. [Vulcan Showcase](https://github.com/aHappend/vulcan-showcase) indexes public engineering packages and **ten reusable SystemVerilog IPs**, not a count of physically verified chips.

### Hardware foundations

[64-Point FFT](https://github.com/aHappend/64-point-fft-hardware): folded streaming SDF, Q1.15, XSim/Python co-verification and routed Virtex-7 results. [Two-Stage CMOS Op-Amp](https://github.com/aHappend/two-stage-cmos-op-amp): TSMC 0.18 μm Miller compensation with Spectre AC/DC/transient verification.

## Publications

- [HyperCut: Fast Inter-Layer Scheduling via Directed Hypergraph and Early Filtering](https://arxiv.org/abs/2608.19296) `https://arxiv.org/abs/2608.19296` — Early filtering and hypergraph-based inter-layer scheduling for tiled DNN accelerators.
- [Argus: A General-Purpose Agentic Reasoning Runtime for Long-Horizon Tasks](https://arxiv.org/abs/2608.05144) `https://arxiv.org/abs/2608.05144` — A persistent, self-evolving runtime for long-horizon agentic reasoning.

## External Links

- [Personal website](https://ahappend.github.io/) `https://ahappend.github.io/`
- [arXiv Author Profile](https://arxiv.org/a/0009-0002-5674-7448.html) `https://arxiv.org/a/0009-0002-5674-7448.html`
- [ORCID](https://orcid.org/0009-0002-5674-7448) `https://orcid.org/0009-0002-5674-7448`
- [X](https://x.com/hapouterwall) `https://x.com/hapouterwall`
- [Instagram](https://instagram.com/hapouterwall) `https://instagram.com/hapouterwall`
- [YouTube](https://www.youtube.com/@hapouterwall) `https://www.youtube.com/@hapouterwall`
- [Linktree](https://linktr.ee/sufeng_guo) `https://linktr.ee/sufeng_guo`

## Tools

`Python` `C / basic C++` `TypeScript` `SystemVerilog` `Verilog` `React` `Linux`

## Contact

- [Nanjing University email](mailto:sufeng_guo@smail.nju.edu.cn) `sufeng_guo@smail.nju.edu.cn`
- [Gmail](mailto:hapouterwall@gmail.com) `hapouterwall@gmail.com`
- [QQ Mail](mailto:sufeng_guo@qq.com) `sufeng_guo@qq.com`
