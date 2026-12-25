# Hi, I'm Andrei Belousov 👋

**Software Engineering student at ITMO University (2nd year) — C++ systems & backend developer.**

I focus on low-level performance, computer architecture, and memory internals: custom allocators and smart pointers, ELF/RISC-V binary parsing, floating-point emulation (IEEE 754 and AI FP8 formats), and a CPU cache simulator in SystemVerilog. Strong grasp of POSIX, memory models, and sanitizers.

[![Telegram](https://img.shields.io/badge/Telegram-%40andbel2-26A5E4?style=flat-square&logo=telegram)](https://t.me/andbel2)
[![Email](https://img.shields.io/badge/Email-andbel2%40bk.ru-8B89CC?style=flat-square)](mailto:andbel2@bk.ru)

---

## 🧰 Tech Stack

**Core:**
![C](https://img.shields.io/badge/C-11-A8B9CC?style=flat-square)
![C++](https://img.shields.io/badge/C%2B%2B-20%20%2F%2023-00599C?style=flat-square&logo=cplusplus)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake)
![GoogleTest](https://img.shields.io/badge/GoogleTest-4285F4?style=flat-square)
![CTest](https://img.shields.io/badge/CTest-34495E?style=flat-square)

**Tooling & quality:**
![Sanitizers](https://img.shields.io/badge/Sanitizers-ASan%20%C2%B7%20TSan%20%C2%B7%20UBSan-8E44AD?style=flat-square)
![Valgrind](https://img.shields.io/badge/Valgrind-8E44AD?style=flat-square)
![GDB](https://img.shields.io/badge/GDB-8E44AD?style=flat-square)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git)

**Systems & hardware:**
![SystemVerilog](https://img.shields.io/badge/SystemVerilog-Verilog-543978?style=flat-square)
![RISC-V](https://img.shields.io/badge/RISC--V-RV32I-28378D?style=flat-square)
![Logisim](https://img.shields.io/badge/Logisim-digital%20logic-1B8A5A?style=flat-square)
![POSIX](https://img.shields.io/badge/POSIX-Linux-111111?style=flat-square&logo=linux)

**Also:**
![C#](https://img.shields.io/badge/C%23-.NET-512BD4?style=flat-square&logo=csharp)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-SQL-336791?style=flat-square&logo=postgresql)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker)

---

## 🚀 C++ Projects

- **[MyValKey](https://github.com/andbelP/MyValKey)** — in-memory key-value engine in the style of Valkey/Redis: typed storage on `std::variant` (string / list / set / geospatial index), command interpreter with TTL, `maxmemory`, `MEMORY USAGE`, glob `KEYS`. C++23, CMake, GoogleTest.
- **[TTaskScheduler](https://github.com/andbelP/TTaskScheduler)** — lazy task scheduler for computation graphs (DAG): type-erased tasks, `TFuture` dependencies, memoization of computed subgraphs, and custom `any` / `tuple` / `invoke` written from scratch.
- **[circular_buffer](https://github.com/andbelP/circular_buffer)** — STL-compatible allocator-aware ring buffer: raw storage with `std::construct_at` / `std::destroy_at`, strong exception safety, random-access / const / reverse iterators.
- **[shared_ptr](https://github.com/andbelP/shared_ptr)** — custom `shared_ptr` and `weak_ptr` with a reference-counting control block, RAII; covered with GoogleTest / CTest.
- **[PortForwarder](https://github.com/andbelP/PortForwarder)** — asynchronous TCP port forwarder on Boost.Asio (`io_context`, non-blocking sockets, endpoints).
- **Adapters** — header-only range-like pipeline library with `operator|` and custom iterators (`Transform`, `Filter`, `Split`, `Join`, `AggregateByKey`, …); lazy evaluation, O(1) extra memory, no `std::ranges` dependency.
- **HamArc** — error-correcting archiver: custom `.haf` binary format, extended Hamming codes (SECDED — single error correction, double error detection), CLI with create / list / extract / append / delete / concat.

---

## 🖥️ Computer Architecture (ITMO, completed)

Course projects: digital logic, instruction set architectures, memory hierarchy, and number formats — all built from scratch.

- **Blowfish cipher circuit** *(Logisim)* — 16-round Feistel network with 4 S-boxes and a P-array key schedule, verified against a Python reference model.
- **CPU cache simulator** *(SystemVerilog)* — set-associative cache with write-back / write-allocate policies, LRU and Bit-PLRU line replacement, memory-controller FSM with bus arbitration, self-checking testbench.
- **RISC-V disassembler** *(C++20/23)* — ELF32 parsing (`.text`, `.symtab`), decoding of RV32I R/I/S/B/U/J instruction formats, symbol resolution for branch targets, monadic error handling with `std::expected`.
- **Floating-point emulation** *(C++)* — IEEE 754 single/half precision plus AI FP8 formats (`E4M3FN`, `E5M2`, `E2M1`): FMA, 4 rounding modes, subnormals, signed zeros, NaNs.
- **Fixed-point arithmetic** *(C++23)* — configurable two's-complement fixed-point library with overflow control, 4 rounding modes, and `std::expected`-based safe division.

---

## 🧩 Object-Oriented Programming in C# (ITMO, in progress)

C# / .NET 10, xUnit, SOLID, GRASP, and hexagonal architecture (ports & adapters) — a series of domain simulation labs:

- **Lab 1** — space-mining fleet simulation: ships, asteroid belts, ore processing, and contract fulfilment.
- **Lab 2** — planetary colony economy: buildings and multi-tier recipes with factory, prototype, and builder patterns.
- **Lab 3** — production calculator built with hexagonal architecture: domain core isolated behind ports, external API integrated through adapters, decorated with logging and caching proxies.
- **Lab 4** — fleet operations: chain-of-responsibility orders, visitors for fleet statistics, mediator between headquarters and fleets.
- **Lab 5** — in progress.

---

## 🐍 Python & Bots

- **vkGroupPanel_bot** — asynchronous Telegram bot (aiogram, FSM, APScheduler, SQLite) that moderates VK communities via the VK API: background scanning of walls and comments, black-list filtering, admin-only commands.
- **[SmartCreditOffice](https://github.com/AlphaHackaton/SmartCreditOffice)** — fintech service for entrepreneurs (Alfa-Bank hackathon), built by a team of 3 with Spec-Driven Development on a FastAPI / PostgreSQL / SQLAlchemy 2.0 backend; my role — frontend developer (dev3).
- **Custom MCP server** — Python / JSON-RPC 2.0 server exposing algorithm-difficulty tools to AI coding agents.
- **Data analysis** — NumPy, pandas, Matplotlib.

---

## 🏆 Experience & Achievements

- **Yandex, introductory practice (2026)** — team of 5 students, bug fixing and performance optimization of an existing C++ microservice.
- **Olympiad prize winner (2025)** — Belchonok and Gazprom informatics olympiads.
- **T-Algorithms, track B' (Tinkoff Education, 2024)** — advanced algorithms: segment trees, treaps, string algorithms, flows and matchings, computational geometry.
- **ITMO × Avito course "AI Technologies in Software Development" (2026, completed)** — prompt engineering and Spec-Driven Development.

---

## 🎓 Education

- **ITMO University** — BSc, Software Engineering, 2025–2029 (2nd year).
- **SESC UrFU** — Mathematics & Computer Science track, grades 10–11, 2023–2025.

---

### 🔧 Currently

Finishing the OOP course (Lab 5) and preparing public repositories for the Computer Architecture and C# projects.
