# Quick Start Guide (5 Minutes)

## Installation & Build (2 minutes)

### Step 1: Download
```bash
git clone https://github.com/YOUR_USERNAME/space-mission-scheduler.git
cd space-mission-scheduler
```

### Step 2: Create Build Directory
```bash
mkdir build && cd build
```

### Step 3: Build
```bash
cmake ..
cmake --build .
```

**That's it!** The executable is in `bin/SpaceScheduler`

## First Run (3 minutes)

### Run the Program
```bash
# Linux/macOS
./bin/SpaceScheduler

# Windows
bin\SpaceScheduler.exe
```

### Try These Steps

1. **See the Menu** - Program shows 8 options
2. **Option 1**: Add Satellite
   - Name: "MyCom"
   - Capacity: 5000
3. **Option 2**: View Network
   - See the satellite you just added
4. **Option 3**: Enqueue Task
   - Name: "Test Task"
   - Priority: 1 (HIGH)
5. **Option 4**: View Tasks
   - See your queued task
6. **Option 6**: View Analytics
   - See system statistics
7. **Option 8**: Exit

## Run Tests

```bash
cd build
ctest --output-on-failure
```

Expected: All 23+ tests pass ✓

## Project Structure (Quick Reference)

```
space-mission-scheduler/
├── build/              # Build output (created by you)
├── include/            # Header files (.h)
├── src/                # Source files (.cpp)
├── tests/              # Test files
├── docs/               # Documentation
├── CMakeLists.txt      # Build configuration
└── README.md           # Full documentation
```

## Data Structures Demonstrated

| What | Where | How |
|------|-------|-----|
| Graph | Satellites connected | Option 2 view network |
| Heap | Task priority | Option 4 view queue |
| Tree | Mission hierarchy | (In future options) |
| List | Task history | (In services) |
| Hash | Component lookup | Option 5 manage components |
| Stack | Undo/Redo | Option 7 undo/redo |

## Common Issues

### "CMake not found"
→ Install CMake from https://cmake.org/download/

### "No compiler found"
→ Install GCC (Linux), Clang (Mac), or MSVC (Windows)

### "ctest: command not found"
→ Already built? Run from build/ directory

### Build fails
→ Check you have C++17 compiler: `g++ --version`

## Next Steps

- Read [README.md](../README.md) for full feature list
- Check [DESIGN.md](../docs/DESIGN.md) for architecture
- Review [DATA_STRUCTURES.md](../docs/DATA_STRUCTURES.md) for algorithms
- Explore code in `include/` and `src/`

## Code Examples

### Add Satellite Programmatically
```cpp
Satellite sat(1, "SAT-1", 5000.0);
resourceManager->addSatellite(sat);
```

### Enqueue Task
```cpp
Task task(1, "Calibrate", TaskPriority::HIGH);
schedulerService->enqueueTask(task);
```

### Get Highest Priority Task
```cpp
Task next = schedulerService->peekNextTask();
std::cout << "Next: " << next.getName() << "\n";
```

### Traverse Satellite Network
```cpp
auto path = graph.bfs(startId);  // Breadth-first search
auto nodes = graph.dijkstra(startId);  // Shortest path
```

---

**You're ready to go!** Ask questions, explore the code, and have fun. 🚀
