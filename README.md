```text
╔════════════════════════════════════════════════════════════════════════════╗
║                                                                            ║
║   ABHINAV SAI PAVAN KALYAN                                                 ║
║   ──────────────────────────────────────────────────────────────────────   ║
║   Application Developer · IBM India                                        ║
║                                                                            ║
║   Enterprise CMS (Adobe AEM)  ·  Backend Systems  ·  Bare-Metal Firmware   ║
║                                                                            ║
║   ◆  Guntur, Andhra Pradesh, India                                         ║
║   ◆  Patent IN 202541034995 — AI Crop Protection (2025)                    ║
║   ◆  B.E. CSE, Sathyabama Institute — GPA 8.32 / 10                        ║
║                                                                            ║
╚════════════════════════════════════════════════════════════════════════════╝
```

<p align="center">
  <a href="https://www.linkedin.com/in/abhinav3101/"><img src="https://img.shields.io/badge/LinkedIn-abhinav3101-0A66C2?style=flat-square&logo=linkedin&logoColor=white&labelColor=0d1117" alt="LinkedIn"/></a>
  <a href="mailto:abhinavsai27@gmail.com"><img src="https://img.shields.io/badge/Email-abhinavsai27-D14836?style=flat-square&logo=gmail&logoColor=white&labelColor=0d1117" alt="Email"/></a>
  <a href="https://leetcode.com/u/Abhinav_3101/"><img src="https://img.shields.io/badge/LeetCode-Abhinav__3101-D29922?style=flat-square&logo=leetcode&logoColor=white&labelColor=0d1117" alt="LeetCode"/></a>
  <a href="https://github.com/Abhi310124?tab=repositories"><img src="https://img.shields.io/badge/Repositories-13-8B949E?style=flat-square&logo=github&logoColor=white&labelColor=0d1117" alt="Repositories"/></a>
</p>

---

## 01 · WHOAMI

```text
ROLE          Application Developer @ IBM India
FOCUS         Enterprise content management on Adobe Experience Manager
PATENT        IN 202541034995 · AI-driven crop protection · filed 2025
EDUCATION     B.E. Computer Science · Sathyabama Institute · GPA 8.32/10
LOCATION      Guntur, Andhra Pradesh, India  (UTC+5:30)

INTEREST      What happens between the register write and the HTTP response.
              I like knowing the whole path down — which is why the same
              GitHub account holds a hand-written Cortex-M4 task scheduler
              and a Next.js monorepo.

CURRENTLY     AEM component architecture at IBM · bare-metal ARM after hours
```

---

## 02 · RANGE

Most of what I build sits somewhere on this stack. The right column is the
repository where that layer actually lives — not aspiration, working code.

```text
        ┌──────────────────────────────────────────────┬─────────────────────┐
  L7    │  Web & Mobile      Next.js · TS · Tailwind   │  Smart-Waste-Mgmt   │
        ├──────────────────────────────────────────────┼─────────────────────┤
  L6    │  Services & APIs   Node · Express · JWT      │  Video-Hosting-BE   │
        ├──────────────────────────────────────────────┼─────────────────────┤
  L5    │  Enterprise CMS    AEM · Sling · OSGi · JCR  │  IBM  (day job)     │
        ├──────────────────────────────────────────────┼─────────────────────┤
  L4    │  Applied CV / ML   YOLOv8 · OpenCV           │  Crop-Protection    │
        ├──────────────────────────────────────────────┼─────────────────────┤
  L3    │  OS Internals      schedulers · semaphores   │  Operating-System   │
        ├──────────────────────────────────────────────┼─────────────────────┤
  L2    │  Kernel / RTOS     PendSV switch · SysTick   │  MCU-Projects       │
        ├──────────────────────────────────────────────┼─────────────────────┤
  L1    │  Silicon           Cortex-M4 MMIO · NVIC     │  MCU-Projects       │
        └──────────────────────────────────────────────┴─────────────────────┘
```

---

## 03 · SELECTED WORK

### ◆ AI Crop Protection System &nbsp;`PATENT IN 202541034995`

Field-deployed farm surveillance on a Raspberry Pi 5. YOLOv8 identifies
crop-damaging animals from a live camera feed at **93% detection accuracy**,
triggers species-appropriate deterrent audio, reads soil water level through an
MCP3208 ADC, and pushes alerts to a Blynk IoT dashboard for remote management.

```text
STACK     Python · YOLOv8 · OpenCV · Raspberry Pi 5 · MCP3208 · Blynk
STATUS    Patent filed 2025 · deployed on real farmland
```

[`→ repository`](https://github.com/Abhi310124/An-Intelligent-IoT-Based-Crop-Protection-System-with-AI-Driven-Animal-Detection-and-Water-Management)

---

### ◆ MCU-Projects — Bare-Metal STM32F407

Eleven progressive firmware projects on a Cortex-M4, written with **no HAL, no
CMSIS and no RTOS** — every peripheral driven by register addresses taken from
RM0090. It builds from clock-gating a GPIO port to a hand-written preemptive
scheduler: five tasks, per-task stacks carved out of SRAM by hand, task control
blocks, `PendSV` context switching and a SysTick tick.

```text
COVERS    MMIO & clock gating · EXTI/NVIC routing · WFI sleep & wake
          fault handlers that decode the stacked PC · MSP→PSP switch
          DWT cycle-counter timing · preemptive context switching
STACK     C · ARM assembly · arm-none-eabi-gcc · STM32CubeIDE
```

[`→ repository`](https://github.com/Abhi310124/MCU-Projects)

---

### ◆ Scalable Video Hosting Backend

A production-shaped REST API for video hosting. Layered MVC under `src/` —
controllers, models, routes, middlewares, database and utils kept separate —
with JWT access and refresh token rotation, bcrypt password hashing, and
Mongoose schema validation across videos, comments, likes and subscriptions.

```text
STACK     Node.js · Express · MongoDB · Mongoose · JWT · bcrypt
```

[`→ repository`](https://github.com/Abhi310124/Scalable-Video-Hosting-Backend)

---

### ◆ Smart Waste Management

A multi-target monorepo — `web/`, `mobile/` and `backend/` alongside a Next.js
App Router frontend — built with TypeScript, Tailwind and shadcn/ui components.

```text
STACK     Next.js · TypeScript · Tailwind · shadcn/ui · pnpm
```

[`→ repository`](https://github.com/Abhi310124/Smart-Waste-Management)

---

### ◆ Operating-System — Concurrency From Scratch

CPU scheduling and synchronisation primitives implemented directly in C/C++
rather than described: FCFS, SJF non-preemptive and round-robin schedulers;
dining philosophers, producer–consumer, reader–writer and raw semaphores;
zombie and orphan process demonstrations; deliberate race conditions. Includes
solved LeetCode concurrency problems (`1203`, `1316`).

```text
STACK     C · C++ · POSIX threads
```

[`→ repository`](https://github.com/Abhi310124/Operating-System)

---

## 04 · REPOSITORY INDEX

| Repository | Domain | Language |
|:---|:---|:---|
| [MCU-Projects](https://github.com/Abhi310124/MCU-Projects) | Bare-metal STM32F407 firmware · preemptive scheduler | C · ASM |
| [Crop Protection](https://github.com/Abhi310124/An-Intelligent-IoT-Based-Crop-Protection-System-with-AI-Driven-Animal-Detection-and-Water-Management) | Patented AI/IoT farm surveillance | Python |
| [Operating-System](https://github.com/Abhi310124/Operating-System) | Schedulers, semaphores, process states | C++ |
| [Scalable-Video-Hosting-Backend](https://github.com/Abhi310124/Scalable-Video-Hosting-Backend) | Layered REST API with JWT rotation | JavaScript |
| [Smart-Waste-Management](https://github.com/Abhi310124/Smart-Waste-Management) | Next.js monorepo · web + mobile + backend | TypeScript |
| [Smart-Device-Management-Platform](https://github.com/Abhi310124/Smart-Device-Management-Platform) | Device management API surface | JavaScript |
| [NodeJS_Projects](https://github.com/Abhi310124/NodeJS_Projects) | Servers, filesystem, custom logging | JavaScript |
| [JS-Projects](https://github.com/Abhi310124/JS-Projects) | DOM, events, localStorage exercises | JavaScript |
| [Forest-Fire-Prediction](https://github.com/Abhi310124/Forest-Fire-Prediction) | Predictive modelling | Python |
| [Blood-Vessel-Segmentation](https://github.com/Abhi310124/Blood-Vessel-Segmentation-For-Retinal-Disease) | Retinal image segmentation | MATLAB |
| [Ionospheric Anomalies](https://github.com/Abhi310124/Predicting-the-ionopsheric-anamalies-) | Time-series anomaly detection | Jupyter |
| [Resume_Parser](https://github.com/Abhi310124/Resume_Parser) | Flask resume parsing *(fork)* | HTML · Python |

---

## 05 · STACK

```text
LANGUAGES     C · C++ · Python · Java · JavaScript · TypeScript · ARM asm
FIRMWARE      Cortex-M4 · raw MMIO · SysTick · NVIC / EXTI · PendSV · DWT
ENTERPRISE    Adobe AEM · Sling Models · OSGi · JCR · AEM Workflows
BACKEND       Node.js · Express · REST · JWT (access + refresh) · bcrypt
DATA          MongoDB · Mongoose
FRONTEND      Next.js · React · TypeScript · Tailwind · shadcn/ui
AI / CV       YOLOv8 · OpenCV · predictive modelling · image segmentation
HARDWARE      Raspberry Pi 5 · STM32F407 Discovery · MCP3208 ADC · Blynk
TOOLING       Git · STM32CubeIDE · Postman · Linux · VS Code
```

<p align="center">
  <img src="https://skillicons.dev/icons?i=c,cpp,python,java,js,ts,nodejs,express,mongodb,nextjs,tailwind,opencv,raspberrypi,linux,git&theme=dark&perline=15" alt="stack"/>
</p>

---

## 06 · ACTIVITY

```text
LANGUAGE DISTRIBUTION                         12 code repos  (+1 profile repo)

  JavaScript · TypeScript   █████████████████░░░░░░░░░░░░░░░░░░░░░░░   5
  C · C++ · ARM assembly    ███████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░   2
  Python                    ███████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░   2
  MATLAB                    ███░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░   1
  Jupyter Notebook          ███░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░   1
  HTML · Flask  (fork)      ███░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░   1

  Spread deliberately: firmware and OS work in C, services in JS/TS,
  modelling in Python. The low-level repos are the ones I learn from.
```

<p align="center">
  <img src="https://img.shields.io/github/last-commit/Abhi310124/MCU-Projects?style=flat-square&label=latest%20push&labelColor=0d1117&color=d29922" alt="Last commit"/>
  <img src="https://img.shields.io/github/languages/count/Abhi310124/Smart-Waste-Management?style=flat-square&label=languages%20in%20monorepo&labelColor=0d1117&color=58a6ff" alt="Language count"/>
  <img src="https://img.shields.io/github/repo-size/Abhi310124/Smart-Waste-Management?style=flat-square&label=largest%20repo&labelColor=0d1117&color=8b949e" alt="Repo size"/>
</p>

---

## 07 · CONTACT

```text
EMAIL         abhinavsai27@gmail.com
LINKEDIN      linkedin.com/in/abhinav3101
LEETCODE      leetcode.com/u/Abhinav_3101
LOCATION      Guntur, Andhra Pradesh, India  ·  UTC+5:30
OPEN TO       backend & systems roles · embedded work · collaboration
```

<br/>

<p align="center">
  <i>Build it low enough that you know why it works.</i>
</p>
