# Wonmock Lee

Graphics engineer at **Hyundai AutoEver**. B.S. in Mechanical Engineering, working on renderers and physics simulation in C++.

**Portfolio → [English](https://winteradio.github.io/en/) · [한국어](https://winteradio.github.io/)** · tot4766@gmail.com · [LinkedIn](https://www.linkedin.com/in/wonmock-lee-642302216/) · [Blog](https://gong-si.tistory.com/)

## Projects

| [Game Engine](https://winteradio.github.io/en/engine.html) | [Particle & SPH](https://winteradio.github.io/en/fluid.html) | [Human Animation](https://winteradio.github.io/en/lab.html) |
|:---:|:---:|:---:|
| <a href="https://winteradio.github.io/en/engine.html"><img src="https://winteradio.github.io/assets/portfolio/directional.webp" height="130" alt="Dragons under a directional light in Game Engine"></a> | <a href="https://winteradio.github.io/en/fluid.html"><img src="https://winteradio.github.io/assets/portfolio/fluid.webp" height="130" alt="2D SPH particles in DirectX 11"></a> | <a href="https://winteradio.github.io/en/lab.html"><img src="https://winteradio.github.io/assets/portfolio/walk.webp" height="130" alt="Character tracking a BVH walking motion"></a> |
| 2025.12 – present | 2021 – 2023.06 | 2021.08 – 2022.03 |

### Game Engine

[Repository](https://github.com/Winteradio/Game-Engine) · C++17, OpenGL 4.5, Vulkan 1.2 (in progress)

- World, Render, RHI and Asset run on separate workers and hand over command lists
- Deferred rendering with directional, point and spot lights, directional shadow mapping
- 1M rotating instances in Release: 185 → about 45 ms per frame ([#25](https://github.com/Winteradio/Game-Engine/issues/25))
- Vulkan backend on the shared RHI, device memory sub-allocated with TLSF

| Sub project | Core | |
|---|---|---|
| [Container](https://github.com/Winteradio/Container) | Robin Hood HashTable, Arena, LinearArena, TLSFArena | [Details](https://winteradio.github.io/en/container.html) |
| [Memory](https://github.com/Winteradio/MemoryPool) | Mark & Sweep GC with a time budget for purge | [Details](https://winteradio.github.io/en/memory.html) |
| [ECS](https://github.com/Winteradio/ECS-with-Scene-and-Node) | Entity, Component, Node, and a System graph sorted by dependency | [Details](https://winteradio.github.io/en/ecs.html) |
| [Reflection](https://github.com/Winteradio/Reflection) | `GENERATE` / `PROPERTY` / `METHOD` macros, TypeInfo, Cast | [Details](https://winteradio.github.io/en/reflection.html) |

### Particle & SPH

- 2D SPH in DirectX 11, particle collision, damped spring and picking

### Human Animation

- Undergraduate research intern at CGR Lab, Hanyang University
- Tracks a BVH walking motion in DART with stable PD control and per-DOF gains

## Work

- **Hyundai AutoEver** (2024.01 – present): initial glTF renderer with GPU skinning, 90%+ fewer draw calls in map rendering, 70–80% shorter loading time with KTX2/ASTC
- **LG Electronics VS** (2022.07 – 08, 2022.12 – 2023.03): in-vehicle media streaming with Cinemo API and DLNA

## Stack

C++ · OpenGL · Vulkan · DirectX 11 · GLSL · glTF · CMake · Python

[![Solved.ac Profile](http://mazassumnida.wtf/api/v2/generate_badge?boj=tot4766)](https://solved.ac/tot4766/)
