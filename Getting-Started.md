````markdown
# Getting Started

This guide will walk you through downloading, compiling, and running your first simulation with CargoForge-C. 🚀

---
### ## Prerequisites

Before you begin, make sure you have a standard C development environment installed, which includes:

* **A C Compiler:** such as `gcc` or `clang`.
* **Build Automation Tool:** `make`.
* **Version Control:** `git` (to download the code).

---
### ## Step 1: Get the Code

Open your terminal, navigate to the directory where you want to store the project, and clone the repository.

```bash
git clone [https://github.com/your-username/CargoForge-C.git](https://github.com/your-username/CargoForge-C.git)
cd CargoForge-C
````

### \#\# Step 2: Build the Project

The project uses a `Makefile` that handles all compilation and linking for you. Simply run the `make` command from the project's root directory.

```bash
make
```

This command compiles all the `.c` source files into `.o` object files and links them into a single executable file named **`cargoforge`**.

-----

### \#\# Step 3: Run Your First Simulation

You can now run the simulator. It requires two arguments: a path to a ship configuration file and a path to a cargo manifest file. Sample files are included in the `examples/` directory.

```bash
./cargoforge examples/sample_ship.cfg examples/sample_cargo.txt
```

-----

### \#\# Step 4: Understand the Output

If successful, the program will print a complete stability analysis report to your terminal.

```
--- CargoForge Stability Analysis ---

Ship Specs: 150.00 m × 25.00 m | Max Weight: 5000.00 t
----------------------------------------------------------------------
  - HeavyMachinery    | Pos (X,Y): (   0.00,    0.00) | 35.20 t
  - ContainerB        | Pos (X,Y): (   8.00,    0.00) | 25.00 t
  ... (list of all placed cargo) ...

Load Summary
  - Placed / Total items: 6 / 6
  - Total loaded weight : 139.00 t (2.8 % of max)
  - CG (Lon / Trans)    : 6.6 % / 7.6 % | Balance: Warning
  - Metacentric Height (GM): 1.63 m | Stability: Stable
```

  * **Placement Plan:** This section shows the final calculated `(X,Y)` coordinates for each piece of cargo on the deck.
  * **Load Summary:** This provides the key metrics for the loaded vessel. The most important value is the **Metacentric Height (GM)**. A positive GM indicates the vessel is stable.

-----

### \#\# Next Steps

Now that you've run a simulation, you can create your own scenarios by learning about the **[[File Formats](https://www.google.com/search?q=file-formats)](https://www.google.com/search?q=file-formats)** or dive into the code by reading about the **[[Code Architecture](https://www.google.com/search?q=code-architecture)](https://www.google.com/search?q=code-architecture)**.

```
