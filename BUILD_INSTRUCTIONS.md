# Build Instructions

## System Requirements

### Minimum
- CMake 3.20 or later
- C++17 compatible compiler
- 500 MB disk space
- Git (optional, for version control)

### Supported Platforms
- Linux (GCC 7+, Clang 5+)
- macOS (Clang)
- Windows (MSVC 2019+, MinGW)

## Step-by-Step Build

### 1. Prerequisites Installation

#### Ubuntu/Debian
```bash
sudo apt-get update
sudo apt-get install -y build-essential cmake git
```

#### macOS
```bash
# Install Xcode Command Line Tools
xcode-select --install

# Install CMake (if not already)
brew install cmake
```

#### Windows
- Download Visual Studio Community (includes MSVC)
- Download CMake from https://cmake.org/download/
- Add CMake to PATH during installation

### 2. Clone Repository
```bash
git clone https://github.com/YOUR_USERNAME/space-mission-scheduler.git
cd space-mission-scheduler
```

### 3. Create Build Directory
```bash
mkdir build
cd build
```

### 4. Configure with CMake
```bash
# Standard build
cmake ..

# With specific generator (Windows)
cmake -G "Visual Studio 16 2019" ..

# With specific generator (Unix)
cmake -G "Unix Makefiles" ..

# Debug build with symbols
cmake -DCMAKE_BUILD_TYPE=Debug ..

# Release build with optimizations
cmake -DCMAKE_BUILD_TYPE=Release ..
```

### 5. Build
```bash
# Using CMake
cmake --build .

# Using native build system
make           # Linux/macOS
nmake          # Windows MSVC
mingw32-make   # Windows MinGW
```

### 6. Run Tests
```bash
# All tests
ctest --output-on-failure

# Specific test
ctest -R DataStructuresTest --output-on-failure

# With verbose output
ctest --verbose
```

### 7. Run Application
```bash
# Linux/macOS
./bin/SpaceScheduler

# Windows
bin\SpaceScheduler.exe
```

## Build Configuration Options

### Environment Variables
```bash
# Set compiler
export CC=gcc
export CXX=g++

# Set architecture
export CFLAGS="-march=native"
```

### CMake Flags
```bash
# Debug symbols + optimizations
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_FLAGS="-O2" ..

# With compiler warnings
cmake -DCMAKE_CXX_FLAGS="-Wall -Wextra -pedantic" ..

# Specify install prefix
cmake -DCMAKE_INSTALL_PREFIX=/usr/local ..
```

## Compiler-Specific Notes

### GCC
```bash
# C++17 support from GCC 7+
cmake -DCMAKE_CXX_COMPILER=g++ -DCMAKE_CXX_FLAGS="-std=c++17" ..

# With maximum warnings
cmake -DCMAKE_CXX_FLAGS="-Wall -Wextra -Wpedantic -Werror" ..
```

### Clang
```bash
# C++17 support from Clang 5+
cmake -DCMAKE_CXX_COMPILER=clang++ ..

# With thread sanitizer
cmake -DCMAKE_CXX_FLAGS="-fsanitize=thread" ..

# With address sanitizer
cmake -DCMAKE_CXX_FLAGS="-fsanitize=address" ..
```

### MSVC
```bash
# Using Visual Studio
cmake -G "Visual Studio 16 2019" ..

# Using command line
cmake --build . --config Release
```

## Troubleshooting

### "CMake not found"
```bash
# Ubuntu/Debian
sudo apt-get install cmake

# macOS
brew install cmake

# Windows: Download from https://cmake.org/download/
```

### "Compiler not found"
```bash
# Ubuntu/Debian
sudo apt-get install build-essential g++

# macOS
xcode-select --install

# Windows
# Download Visual Studio Community
```

### "fatal error: gtest/gtest.h not found"
→ CMake will auto-download it on first build  
→ Ensure internet connection during cmake ..

### Build fails with C++17 errors
```bash
# Check compiler version
g++ --version      # Should be 7+
clang++ --version  # Should be 5+

# Force C++17
cmake -DCMAKE_CXX_STANDARD=17 -DCMAKE_CXX_STANDARD_REQUIRED=ON ..
```

### Tests won't run
```bash
# Ensure in build directory
cd build

# Run ctest with verbose
ctest --verbose --output-on-failure

# Or run executable directly
./bin/DataStructuresTest
```

## Clean Build

```bash
# Remove build directory
rm -rf build

# Recreate
mkdir build && cd build

# Full rebuild
cmake ..
cmake --build . --clean-first
```

## Install (Optional)

```bash
# From build directory
cmake --install .

# Specify location
cmake --install . --prefix ~/.local

# Then run from anywhere
~/.local/bin/SpaceScheduler
```

## Advanced Build Options

### Static Binary
```bash
cmake -DCMAKE_EXE_LINKER_FLAGS="-static" ..
```

### Parallel Build
```bash
cmake --build . -j 4  # Use 4 cores
```

### Verbose Build
```bash
cmake --build . --verbose
```

### Generate Compilation Database
```bash
cmake -DCMAKE_EXPORT_COMPILE_COMMANDS=ON ..
```

## Performance Verification

### Time Build
```bash
time cmake --build .
```

### Check Binary Size
```bash
ls -lh bin/SpaceScheduler
```

### Profile Execution
```bash
# With time
time ./bin/SpaceScheduler

# With perf (Linux)
perf stat ./bin/SpaceScheduler
```

## Continuous Integration

### GitHub Actions
Build runs automatically on:
- Push to main
- Pull requests
- Manual trigger

Configuration in `.github/workflows/build.yml`

### Local CI Simulation
```bash
# Run like CI
mkdir build && cd build
cmake ..
cmake --build .
ctest --output-on-failure
```

---

**Build complete! Time to explore.** 🚀
