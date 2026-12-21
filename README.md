# C++ Programming Fundamentals (`Problemas`)

![C++](https://img.shields.io/badge/Language-C++-00599C?logo=cplusplus&logoColor=white)
![CLI](https://img.shields.io/badge/Interface-Console%20CLI-4D4D4D)

> **Language / Idioma:** [English](#english) | [Español](#espanol)

---

<a id="english"></a>
## English

A foundational collection of 9 standalone C++ console exercises covering control flow, loops, string parsing, basic statistics, bubble sort, dynamic 2D memory allocation (`new`/`delete`), and object-oriented programming.

### Exercise Execution Flow

```mermaid
flowchart LR
    Src["Problema_1.cpp – Problema_9.cpp\nStandalone C++ Sources"] --> Build["C++ Compiler\ng++ / MinGW / MSVC"]
    Build --> Bin["Console Executable\nInteractive stdin / stdout"]
```

### Exercises Index

| File | Topic | Key Concepts |
| :--- | :--- | :--- |
| `Problema_1.cpp` | Odd Numbers & Summation | `for` loops, modulo arithmetic (`%`), accumulators |
| `Problema_2.cpp` | Student Grade Average & Pass/Fail | Iteration, counters, conditional thresholds |
| `Problema_3.cpp` | Menu-Driven Calculator | `switch-case`, `<math.h>` exponentiation, arithmetic |
| `Problema_4.cpp` | Alphanumeric String Splitter | `char[]` traversal, `isdigit()`, `std::string` separation |
| `Problema_5.cpp` | Factorial Computation (`N!`) | Iterative multiplication, `double` accumulator |
| `Problema_6.cpp` | Random Array Statistics | `rand()`, bubble sort, mean, median, and mode |
| `Problema_7.cpp` | Tenure & Salary Bonus Calculator | Nested conditional branching, percentage calculations |
| `Problema_8.cpp` | Admission Eligibility Validator | Compound boolean expressions (age & GPA criteria) |
| `Problema_9.cpp` | Dynamic Matrix Normalization | OOP (`class matriz`), double pointers (`float **`), constructor/destructor memory management |

### Project Structure

```text
Problemas/
├── Problema_1.cpp ... Problema_9.cpp   # Standalone C++ console exercises
└── README.md
```

### Quick Start (Local Compilation)

Compile and run any exercise with `g++` (note: exercises were originally written for Windows consoles and invoke `system("PAUSE")` / `system("CLS")`; remove those calls when compiling on Linux/macOS):

```bash
git clone https://github.com/GeneralMichi/Problemas.git
cd Problemas
g++ -std=c++17 Problema_5.cpp -o problema_5
./problema_5
```

---

<a id="espanol"></a>
## Español

Colección de 9 ejercicios independientes de consola en **C++** que cubren estructuras de control, ciclos, manipulación de cadenas, estadística básica, ordenamiento burbuja, asignación dinámica de matrices 2D (`new`/`delete`) y programación orientada a objetos.

### Índice de Ejercicios

- `Problema_1.cpp`: Conteo y sumatoria de números impares.
- `Problema_2.cpp`: Promedio de calificaciones, aprobados y reprobados.
- `Problema_3.cpp`: Calculadora de consola con menú (`switch-case`).
- `Problema_4.cpp`: Separación de dígitos y letras en cadenas alfanuméricas.
- `Problema_5.cpp`: Cálculo iterativo de factorial (`N!`).
- `Problema_6.cpp`: Generación de números aleatorios, ordenamiento burbuja, media, mediana y moda.
- `Problema_7.cpp`: Cálculo de bonos salariales por antigüedad.
- `Problema_8.cpp`: Validación de elegibilidad por edad y promedio.
- `Problema_9.cpp`: Clase `matriz` con punteros dobles (`float **`), cálculo de media y liberación de memoria en destructor.

### Compilación Local

```bash
git clone https://github.com/GeneralMichi/Problemas.git
cd Problemas
g++ -std=c++17 Problema_5.cpp -o problema_5
./problema_5
```