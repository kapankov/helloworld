# Hello, World C++ Template

A simple cross-platform console application that prints "Hello, World!" to the screen. This project is designed as a ready-to-use template for quickly starting any C++ console application.

It includes:
- Modern CMake build system configuration
- Support for GCC, Clang, and MSVC compilers
- Warnings treated as errors (configurable)
- Output binary saved to the `bin/` directory in the project root
- Clean `.gitignore` for development workflows

Perfect for learning, prototyping, or bootstrapping new projects.

---

## How to Build

### 1. Prerequisites

- CMake 3.14 or higher
- A C++17-compatible compiler (g++, clang++, MSVC, etc.)
- Git (optional, for cloning)

### 2. Clone the Project (optional)

```bash
git clone https://github.com/kapankov/helloworld.git
cd helloworld
```

### 3. Create Build Directory

```bash
mkdir build
cd build
```

### 4. Configure with CMake

```bash
cmake ..
```

To disable treating warnings as errors:

```bash
cmake .. -DWARNINGS_AS_ERRORS=OFF
```

### 5. Build the Project

```bash
cmake --build .
```

### 6. Run the Executable

The binary will be copied to the bin/ folder in the project root.

On Linux/macOS:

```bash
./bin/HelloWorld
```

On Windows:

```cmd
.\bin\HelloWorld.exe
```
