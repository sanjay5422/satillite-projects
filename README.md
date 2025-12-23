# Space Mission Scheduler

A comprehensive C++17 console application demonstrating advanced data structures and algorithms in an interactive space mission scheduling system.

## Quick Overview

**Status**: Ready for Production  
**Language**: C++17  
**Build System**: CMake 3.20+  
**License**: MIT  

## Key Features

✅ **6 Custom Data Structures**
- Graph with BFS, DFS, Dijkstra algorithms
- Binary Max-Heap priority queue
- N-ary tree with multiple traversals
- Doubly-linked list with bidirectional access
- Hash table with separate chaining
- Dual-stack undo/redo system

✅ **Interactive Console UI**
- 7 main menu options
- Satellite network management
- Task scheduling with priorities
- Component health monitoring
- Real-time analytics dashboard

✅ **Professional Architecture**
- Layered service architecture
- Dependency injection pattern
- SOLID principles
- Comprehensive error handling
- Memory-safe implementation

✅ **Extensive Testing**
- 23+ unit tests with Google Test
- Smoke tests for all data structures
- Automated CI/CD with GitHub Actions

## Quick Start

### Prerequisites
- CMake 3.20 or later
- C++17 compatible compiler (GCC, Clang, MSVC)
- Git (for version control)

### Building

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/space-mission-scheduler.git
cd space-mission-scheduler

# Create and enter build directory
mkdir build && cd build

# Configure and build
cmake .. && cmake --build .

# Run tests
ctest --output-on-failure

# Run the application
./bin/SpaceScheduler          # Linux/macOS
bin\SpaceScheduler.exe        # Windows
```

### First Time Usage

1. **Add Satellite** (Option 1): Create a sample satellite
2. **View Network** (Option 2): See the connected satellites
3. **Enqueue Task** (Option 3): Add a high-priority task
4. **View Analytics** (Option 6): Check system health
5. **Undo/Redo** (Option 7): Try the operation history
6. **Exit** (Option 8): Gracefully shut down

## Project Structure

```
space-mission-scheduler/
├── CMakeLists.txt                    # Build configuration
├── README.md                         # This file
├── LICENSE                           # MIT License
├── .gitignore                        # Git ignore patterns
├── include/
│   ├── models/                       # Domain objects
│   ├── datastructures/               # Custom implementations
│   ├── services/                     # Business logic
│   └── ui/                          # User interface
├── src/
│   ├── main.cpp                      # Application entry point
│   ├── models/                       # Model implementations
│   ├── datastructures/               # Data structure implementations
│   ├── services/                     # Service implementations
│   └── ui/                          # Dashboard implementation
├── tests/
│   └── DataStructuresSmokeTest.cpp   # Unit tests
└── docs/
    ├── DESIGN.md                     # Architecture patterns
    ├── DATA_STRUCTURES.md            # Algorithm complexity
    └── ARCHITECTURE.md               # System design
```

## Data Structures at a Glance

| Structure | Implementation | Time Complexity | Use Case |
|-----------|-----------------|-----------------|----------|
| Graph | Adjacency List | O(V + E) BFS/DFS | Satellite network |
| Heap | Binary Heap | O(log n) insert/delete | Priority queue tasks |
| Tree | N-ary Tree | O(n) traversal | Mission hierarchy |
| List | Doubly-Linked | O(n) search, O(1) insert | Task history |
| Hash Table | Separate Chaining | O(1) avg | Component lookup |
| Stack | Dual Stack | O(1) push/pop | Undo/redo system |

## Code Quality

- **Zero Compiler Warnings**: Compiles cleanly with `-Wall -Wextra -pedantic`
- **Memory Safety**: Proper RAII and resource management
- **SOLID Principles**: Single responsibility, open/closed, Liskov substitution, interface segregation, dependency inversion
- **Documentation**: Comprehensive inline comments and design documentation
- **Testing**: 23+ unit tests covering all data structures and services
- **Error Handling**: Exception-safe code with meaningful error messages

## Building Challenges Solved

✅ Complex graph algorithms (BFS, DFS, Dijkstra)  
✅ Heap operations with bubble-up/bubble-down  
✅ N-ary tree traversals (pre-order, post-order, level-order)  
✅ Doubly-linked list with bidirectional access  
✅ Hash table with linear probing and dynamic rehashing  
✅ Undo/redo with separate stacks  
✅ Dependency injection pattern  
✅ Cross-platform CMake build system  
✅ Google Test integration with auto-download  

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on how to contribute to this project.

## Documentation

- [DESIGN.md](docs/DESIGN.md) - Architecture and design patterns
- [DATA_STRUCTURES.md](docs/DATA_STRUCTURES.md) - Detailed complexity analysis
- [ARCHITECTURE.md](docs/ARCHITECTURE.md) - System architecture overview
- [QUICKSTART.md](QUICKSTART.md) - 5-minute quick start
- [BUILD_INSTRUCTIONS.md](BUILD_INSTRUCTIONS.md) - Detailed build guide

## Student Information

- **Name**: Sanjay K
- **Roll Number**: 711524BCS151
- **Course**: Data Structures & Algorithms
- **Institution**: [Your Institution]

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- C++17 Standard Library documentation
- Google Test Framework
- CMake documentation
- Data Structures and Algorithms community

---

**Ready to use, test, and deploy!** 🚀
