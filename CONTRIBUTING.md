# Contributing Guidelines

Thank you for your interest in contributing to the Space Mission Scheduler!

## Getting Started

### 1. Fork the Repository
```bash
# On GitHub, click "Fork"
# Then clone your fork
git clone https://github.com/YOUR_USERNAME/space-mission-scheduler.git
cd space-mission-scheduler
```

### 2. Create a Feature Branch
```bash
git checkout -b feature/your-feature-name
```

### 3. Set Up Development Environment
```bash
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Debug ..
cmake --build .
```

## Making Changes

### Code Style

#### Naming Conventions
- **Classes**: `PascalCase` (e.g., `SatelliteGraph`)
- **Methods**: `camelCase` (e.g., `addSatellite`)
- **Variables**: `camelCase` (e.g., `satelliteId`)
- **Constants**: `UPPER_SNAKE_CASE` (e.g., `DEFAULT_CAPACITY`)

#### Formatting
- Use 4 spaces for indentation (no tabs)
- Max line length: 100 characters
- Opening braces on same line: `if (condition) {`
- Comments: Explain WHY, not WHAT

#### Example
```cpp
// Good: Explains purpose
if (capacity < needed) {  // Insufficient storage
    return false;
}

// Bad: Obvious from code
if (capacity < needed) {  // Check capacity
    return false;
}
```

### Code Organization

```cpp
// Class definition order
class MyClass {
public:
    // Public constructors
    MyClass();
    
    // Public methods
    void doSomething();
    
private:
    // Private methods
    void helperMethod();
    
    // Private members
    int privateData;
};
```

## Testing

### Adding Tests
1. Add test case to `tests/DataStructuresSmokeTest.cpp`
2. Use Google Test framework
3. Test both success and failure paths

#### Test Template
```cpp
class MyFeatureTest : public ::testing::Test {
protected:
    MyClass obj;  // Object under test
};

TEST_F(MyFeatureTest, SuccessCase) {
    EXPECT_EQ(obj.getValue(), expected);
}

TEST_F(MyFeatureTest, ErrorCase) {
    EXPECT_THROW(obj.invalidOperation(), std::exception);
}
```

### Running Tests
```bash
cd build
ctest --output-on-failure
```

### Test Coverage
- Aim for >80% code coverage
- Test edge cases and boundaries
- Test error conditions

## Commit Guidelines

### Commit Messages
```
Format: [TYPE] Brief description

Types:
  feat:    New feature
  fix:     Bug fix
  refactor: Code refactoring
  test:    Adding tests
  docs:    Documentation
  chore:   Build/tooling changes

Example: feat: Add satellite connectivity matrix
```

### Atomic Commits
- One logical change per commit
- Commit working code
- Meaningful messages

```bash
git add src/models/Satellite.cpp
git commit -m "feat: Add satellite health degradation"
```

## Pull Request Process

### Before Submitting
1. **Rebase to latest main**
   ```bash
   git fetch origin
   git rebase origin/main
   ```

2. **Run all tests**
   ```bash
   cd build
   cmake ..
   cmake --build .
   ctest --output-on-failure
   ```

3. **Check compilation warnings**
   ```bash
   cmake -DCMAKE_CXX_FLAGS="-Wall -Wextra -pedantic" ..
   ```

4. **Update documentation** if needed

### PR Description Template
```markdown
## Description
Brief explanation of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing Done
- [ ] Unit tests added
- [ ] All tests pass
- [ ] Manual testing completed

## Checklist
- [ ] Code follows style guide
- [ ] Documentation updated
- [ ] No compiler warnings
```

## Code Review Process

Your PR will be reviewed for:
- ✅ Code quality and style
- ✅ Test coverage
- ✅ Performance implications
- ✅ Documentation clarity
- ✅ Breaking changes

## Common Contributing Scenarios

### Adding a New Data Structure

1. **Create header** in `include/datastructures/`
   ```cpp
   #ifndef MY_STRUCTURE_H
   #define MY_STRUCTURE_H
   
   class MyStructure {
   public:
       void operation();
   };
   
   #endif
   ```

2. **Create implementation** in `src/datastructures/`
   ```cpp
   #include "../../include/datastructures/MyStructure.h"
   
   void MyStructure::operation() {
       // Implementation
   }
   ```

3. **Add tests** in `tests/DataStructuresSmokeTest.cpp`
   ```cpp
   class MyStructureTest : public ::testing::Test {
   protected:
       MyStructure obj;
   };
   
   TEST_F(MyStructureTest, BasicOperation) {
       obj.operation();
       EXPECT_TRUE(true);
   }
   ```

4. **Update CMakeLists.txt** if needed
   ```cmake
   src/datastructures/MyStructure.cpp
   ```

### Adding a New Feature

1. **Create or modify domain model** in `include/models/`
2. **Update services** if needed in `include/services/`
3. **Update dashboard** if UI needed in `include/ui/`
4. **Add tests** for new functionality
5. **Update documentation** (README, docs/)

### Fixing a Bug

1. **Write failing test** first
2. **Implement fix** to make test pass
3. **Verify no regressions** with full test suite
4. **Document the fix** in PR description

## Documentation Standards

### Code Comments
```cpp
// Good: Explains the why
// Hash function must handle negative keys
int hash(int key) const {
    return std::abs(key) % table.size();
}

// Bad: Obvious from code
int hash(int key) const {  // Take absolute value and mod
    return std::abs(key) % table.size();
}
```

### README Updates
- Keep Overview section current
- Update feature lists
- Update build instructions if changed

### API Documentation
```cpp
/**
 * Enqueue a task with priority
 * @param task Task to enqueue
 * @throws std::runtime_error If queue is full
 * @note Queue is always maintained in heap order
 * @time Complexity: O(log n)
 * @space Complexity: O(1)
 */
void enqueue(const Task& task);
```

## Performance Guidelines

- ✅ Use appropriate data structures
- ✅ Avoid unnecessary copies
- ✅ Profile before optimizing
- ✅ Document algorithmic complexity
- ✅ Consider memory usage

## Security Considerations

- ✅ Validate user input
- ✅ Avoid buffer overflows
- ✅ Use smart pointers where applicable
- ✅ Sanitize data for edge cases
- ✅ Document security implications

## Questions or Need Help?

- Read existing code
- Check [ARCHITECTURE.md](docs/ARCHITECTURE.md)
- Review [DATA_STRUCTURES.md](docs/DATA_STRUCTURES.md)
- Open an issue with questions

## Recognition

Contributors are recognized in:
- Git commit history
- Pull request comments
- Project acknowledgments section

Thank you for contributing to make this project better! 🎉

---

**Happy coding!**
