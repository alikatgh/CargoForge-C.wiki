# Welcome to the CargoForge-C Wiki!

CargoForge-C is a lightweight, high-performance maritime cargo logistics simulator written in pure C99 with no external dependencies. This project simulates the placement of cargo on a ship's deck and performs advanced naval architecture calculations to assess the stability of the vessel.

## Core Features

* **Modular C99 Code:** The project is organized into distinct modules for parsing, optimization, and analysis, making it easy to maintain and extend.
* **Dynamic Memory Allocation:** Efficiently handles cargo manifests of any size by dynamically allocating memory.
* **Robust File Parsing:** Safely parses ship and cargo data files, providing clear errors for malformed or invalid data.
* **2D Packing Optimizer:** Uses a guillotine packing algorithm to efficiently place cargo in a 2D grid on the ship's deck.
* **Advanced Stability Analysis:** Calculates the ship's final Metacentric Height (GM), providing a true measure of its initial stability based on a realistic (non-box) hull approximation.
* **Automated Testing:** Includes a unit testing suite (`make test`) to ensure code correctness and prevent regressions.

## Key Wiki Pages

* **[Getting Started](getting-started)**: Learn how to compile and run your first simulation.
* **[File Formats](file-formats)**: Understand the structure of the ship and cargo data files.
* **[Code Architecture](code-architecture)**: Get an overview of the project's source code for contributors.
* **[Building and Testing](building-and-testing)**: Learn how to use the Makefile and the testing framework.