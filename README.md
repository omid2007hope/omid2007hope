<div align="center">

# Omid Teimory

**Full-Stack & Systems Developer**  
Austria • 19  
[Portfolio](https://www.omidteimory.com) • [GitHub](https://github.com/omid2007hope) • [LinkedIn](https://www.linkedin.com/in/omidteimory) • [X](https://x.com/Omid2007hope) • [ORCID](https://orcid.org/0009-0006-2568-5853)

<br/>

| Assessed Scope | Files | Hand-Written Code | Scope Exclusions |
| :---: | :---: | :---: | :--- |
| **3 Core Projects** | **449** | **81,593 LOC** | Excludes all dependencies (`node_modules`, third-party packages) & Markdown documentation |

</div>

> Production full-stack platforms (`Next.js 16`, `React 19`, `Node.js`, `MongoDB`) engineered alongside zero-framework `C++23`, bare-metal `NVIDIA CUDA 13.3` (`sm_89`), and real-time `3D WebGL` systems.

---

## 📊 Development Activity

<div align="center">

<img src="https://wakatime.com/share/@Omid2007hope/608e038e-cb14-4e42-86dd-359d81346dd3.svg" width="720"/>

</div>

---

## 🧠 Tech Stack

<div align="center">

### Web & Full-Stack
<img src="https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB"/>
<img src="https://img.shields.io/badge/Next.js_16-000000?style=for-the-badge&logo=next.js&logoColor=white"/>
<img src="https://img.shields.io/badge/TypeScript-000000?style=for-the-badge&logo=typescript&logoColor=3178C6"/>
<img src="https://img.shields.io/badge/JavaScript_ES6+-000000?style=for-the-badge&logo=javascript&logoColor=F7DF1E"/>
<img src="https://img.shields.io/badge/Tailwind_CSS_v4-000000?style=for-the-badge&logo=tailwindcss&logoColor=38B2AC"/>
<img src="https://img.shields.io/badge/Redux_Toolkit-000000?style=for-the-badge&logo=redux&logoColor=764ABC"/>
<img src="https://img.shields.io/badge/Node.js-000000?style=for-the-badge&logo=nodedotjs&logoColor=339933"/>
<img src="https://img.shields.io/badge/Express_4%2F5-000000?style=for-the-badge&logo=express&logoColor=white"/>
<img src="https://img.shields.io/badge/MongoDB-000000?style=for-the-badge&logo=mongodb&logoColor=4EA94B"/>
<img src="https://img.shields.io/badge/REST_APIs-000000?style=for-the-badge&logo=fastapi&logoColor=white"/>
<img src="https://img.shields.io/badge/Stripe-000000?style=for-the-badge&logo=stripe&logoColor=635BFF"/>
<img src="https://img.shields.io/badge/Nginx_HTTP%2F2-000000?style=for-the-badge&logo=nginx&logoColor=009639"/>

### Systems, GPU, AI & 3D
<img src="https://img.shields.io/badge/C%2B%2B23-000000?style=for-the-badge&logo=cplusplus&logoColor=00599C"/>
<img src="https://img.shields.io/badge/C11-000000?style=for-the-badge&logo=c&logoColor=A8B9CC"/>
<img src="https://img.shields.io/badge/CUDA_13.3-000000?style=for-the-badge&logo=nvidia&logoColor=76B900"/>
<img src="https://img.shields.io/badge/CUTLASS_4.8-000000?style=for-the-badge&logo=nvidia&logoColor=76B900"/>
<img src="https://img.shields.io/badge/Python-000000?style=for-the-badge&logo=python&logoColor=3776AB"/>
<img src="https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white"/>
<img src="https://img.shields.io/badge/Babylon.js-000000?style=for-the-badge&logo=webgl&logoColor=E84A5F"/>
<img src="https://img.shields.io/badge/WebGL_Shaders-000000?style=for-the-badge&logo=webgl&logoColor=990000"/>

### Testing, Tooling & Workflow
<img src="https://img.shields.io/badge/Jest_30-000000?style=for-the-badge&logo=jest&logoColor=C21325"/>
<img src="https://img.shields.io/badge/GitHub_Actions-000000?style=for-the-badge&logo=githubactions&logoColor=2088FF"/>
<img src="https://img.shields.io/badge/Postman-000000?style=for-the-badge&logo=postman&logoColor=FF6C37"/>
<img src="https://img.shields.io/badge/VS_Code-000000?style=for-the-badge&logo=visualstudiocode&logoColor=007ACC"/>
<img src="https://img.shields.io/badge/Neovim-000000?style=for-the-badge&logo=neovim&logoColor=57A143"/>

</div>

---

## 🚀 Flagship Projects

* **[PROJECT-AXIOM-AI-LLM](https://github.com/omid2007hope/PROJECT-AXIOM-AI-LLM)** — Zero-framework multimodal LLM training and inference engine (~38K native LOC) in `C++23` (`<stdfloat>`) and bare-metal `CUDA 13.3` (`sm_89`) with split-compiler C-ABI DLL and 3-tier Python MCP stack.
  * Custom WMMA FlashAttention-2 forward/backward kernels, `CUTLASS v4.8.0` EVT BF16 GEMMs (61.6 TFLOPs, 91.0% MFU), PagedAttention 4:1 GQA with COW KV cache (552.6 tok/s), 8-expert Top-2 Sparse MoE, FP32-master AdamW with global L2 clipping.
  * Event-deferred BFC VRAM arena (369.3 GB/s, 85.5% bus), lock-free SPSC prefetching (174 MB RAM), 4 KB write-combined pinned DMA, lossless Byte-Level BPE (0 `<UNK>`, 151,936 slots), native PDF/DOCX/PNG/WAV/MP4 codecs, FNV-1a-checksummed `AXIOM_V2` checkpoints, and 600+ automated C++/CUDA tests.
* **[MOP Simulator v3.7](https://github.com/omid2007hope/MOP-Simulator)** — Autonomous computational physics and AI research platform coupling a sub-millisecond `C++23` RK4 terminal-ballistics engine with a watchdog-guarded `Node.js`/`Express 5` IPC pipeline.
  * ~1,500+ sims/sec (7-layer US Std Atmosphere 1976, G7 & Newtonian Mach 10–22 hypersonic drag, Hugoniot shock & Walker-Wasley SDT, Two-Phase Forrestal, CEB-FIP DIF, Walker-Anderson erosion) plus polyglot C/Rust/Ada/HolyC radar kinematics.
  * Chunked MongoDB telemetry (<50 MB heap), 3-model-failover Gemini Monte Carlo sweeps, 60–144 FPS `Three.js` & `Babylon.js`/React/ECharts WebGL visualizers, 10 CTest suites, and 3 IEEEtran papers.
* **[Velora Shop](https://github.com/omid2007hope/Velora)** ([Live](https://velora.omidteimory.com)) — Multi-domain full-stack e-commerce marketplace and seller portal.
  * `Next.js 14` App Router & Redux Toolkit (7 domains, 14 routes, 401 silent-refresh queue, Edge OpenGraph/JSON-LD SEO) over `Express 4` & `MongoDB`/`Mongoose` (42 REST endpoints, 11 `BaseService` domain services, Zod).
  * Dual-role JWT RBAC with BOLA store-ownership guards, Stripe Payment Intents & signed webhooks, Helmet/CSP, rate limiting, and 22 Jest/Supertest/`mongodb-memory-server` integration tests.
* **[Portfolio Prime](https://github.com/omid2007hope/Portfolio)** ([Live](https://omidteimory.com)) — Production engineering platform behind `Nginx HTTP/2`.
  * `Next.js 16` App Router, `React 19` (React Compiler), `Tailwind CSS v4`, `Express 4`, `MongoDB`/`Mongoose`, passwordless SHA-256 email-OTP Q&A/chat boards, self-hosted GeoIP analytics (`React-Leaflet` & `Recharts`), Cloudinary media pipeline, 1,440-minute AutoTheme orchestration, dynamic Edge OG cards, Schema.org JSON-LD, and Jest 30 / Supertest.
* **[AutoTheme v1.7.0](https://github.com/omid2007hope/autotheme)** ([npm](https://www.npmjs.com/package/@omid2007hope/autotheme)) — Zero-dependency temporal CSS/styling engine (ESM/CJS + TypeScript declarations).
  * $O(1)$ pre-compiled 6-tier specificity engine (exact/recurring dates, year-wrapping ranges, weekdays, minute-resolution time), live DOM/CSS-variable observers, SSR-safe React hook for Tailwind/Bootstrap/CSS, and 97/97 Node tests.

---

## 📚 Publications & Credentials

* **Zenodo:** [omid2007hope/MOP-Simulator](https://zenodo.org/records/22968665)
* **Zenodo:** [On the Impossibility of True Randomness and the Implications of Training Machine Learning Models on Random Binary](https://zenodo.org/records/22676605)
* **IBM SkillsBuild:** [Web Development Fundamentals (Oct 2025)](https://www.credly.com/badges/0fd7da10-c6b0-4677-91d2-5690d72c093d/public_url)
