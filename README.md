
# Antenna Management System

![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![GCC](https://img.shields.io/badge/GCC-A42E2B?style=for-the-badge&logo=gnu&logoColor=white)
![Doxygen](https://img.shields.io/badge/Doxygen-2C4AA8?style=for-the-badge)
![Make](https://img.shields.io/badge/Make-Build_System-555555?style=for-the-badge)

## Overview

A modular antenna management system developed in C, focused on the application of dynamic data structures and graph algorithms.

The system models antennas according to their frequencies and geographical positions, enabling the management of antenna networks, analysis of connections and identification of interference effects.

This project was developed as part of the Computer Systems Engineering degree at IPCA, within the Data Structures and Algorithms course.

## Features

- Loading antenna maps from text files.
- Dynamic antenna management using linked lists.
- Insertion and removal of antennas.
- Graph-based representation of antenna networks.
- Vertex and adjacency list management.
- Directed and undirected graph connections.
- Depth-First Search (DFS).
- Breadth-First Search (BFS).
- Calculation of antenna interference effects.
- Dynamic memory allocation and management.
- Modular architecture using static libraries.
- Technical documentation generated with Doxygen.

## Technologies & Concepts

| Technology / Concept | Application |
| --- | --- |
| C | Core programming language |
| Linked Lists | Dynamic antenna storage |
| Graphs | Antenna network representation |
| DFS & BFS | Graph traversal |
| Pointers | Dynamic data structures |
| File Handling | Antenna map import |
| Static Libraries | Modular compilation |
| GCC & Make | Compilation and build automation |
| Doxygen | Source code documentation |

## Project Structure

```text
GestaoAntenas/
├── principal.c
├── main.c
├── estruturas.h
├── listas.c
├── listas.h
├── grafos.c
├── grafos.h
├── ficheiros.c
├── ficheiros.h
├── efeitonefasto.c
├── efeitonefasto.h
├── mapaantenas.txt
├── makefile
├── Doxyfile
├── html/
└── latex/
```

### Core Modules

| Module | Responsibility |
| --- | --- |
| `principal.c` | Main application entry point for the Makefile build |
| `estruturas.h` | Shared data structures |
| `listas.c` | Linked list operations |
| `grafos.c` | Graph management and traversal algorithms |
| `ficheiros.c` | File reading and antenna map processing |
| `efeitonefasto.c` | Interference effect calculation |
| `mapaantenas.txt` | Input antenna map |

## Getting Started

### Prerequisites

- GCC compiler
- GNU Make
- Git

## Academic Context

| | |
| --- | --- |
| Institution | IPCA |
| Degree | Computer Systems Engineering |
| Course | Data Structures and Algorithms |
| Academic Year | 2024/2025 |

## Author

**Guilherme Costa Araújo**

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/GuiCostaDev21)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/guilherme-costa-1088723b4/)

---

Developed as an academic project for educational purposes.
