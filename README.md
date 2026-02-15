# sigma.text

**Modular C String Utilities Library**  
Part of the SigmaCore Project

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![Version](https://img.shields.io/badge/version-1.0.0-green.svg)](https://github.com/badkraft/sigma.text)

## Overview

sigma.text is a standalone C library providing string manipulation utilities with an interface-based architecture. It operates independently using minimal memory allocations while maintaining compatibility with the full SigmaCore memory system.

### Key Features

- **String Interface** - 8 operations: length, copy, dupe, concat, format, compare, to_array, dispose
- **StringBuilder** - Dynamic string builder with 14 operations including append, format, capacity management
- **Standalone Operation** - Uses only sigma.core.alloc (minimal malloc wrapper)
- **Memory Safe** - Zero leaks, fully validated with valgrind
- **farray-Compatible** - Memory layout supports future iterator implementations
- **Dual-Mode** - Works with sigma.core.alloc or sigma.memory

## Quick Start

### Installation

```bash
# Build and package
cbuild compile
cpack text

# Publish system-wide
sudo /usr/local/scripts/cpub text
```

Library installed to: `/usr/local/packages/sigma.text.o`  
Headers installed to: `/usr/local/include/sigma.text/`

### Basic Usage

```c
#include <sigma.text/strings.h>
#include <sigma.core/alloc.h>

int main(void) {
    // String operations
    string s1 = String.dupe("Hello");
    string s2 = String.format(" %s!", "World");
    string result = String.concat(s1, s2);
    printf("%s\n", result); // "Hello World!"
    
    // StringBuilder operations
    string_builder sb = StringBuilder.new(64);
    StringBuilder.append(sb, "Line 1");
    StringBuilder.appendl(sb, "Line 2");  // with newline
    StringBuilder.appendf(sb, "Count: %d", 42);
    string output = StringBuilder.toString(sb);
    
    // Cleanup
    String.dispose(s1);
    String.dispose(s2);
    String.dispose(result);
    String.dispose(output);
    StringBuilder.dispose(sb);
    
    return 0;
}
```

### Compiling with sigma.text

```bash
gcc -I/usr/local/include -c mycode.c -o mycode.o
gcc mycode.o -L/usr/local/packages -l:sigma.text.o -l:sigma.core.alloc.o -o myapp
```

## API Reference

### String Interface

```c
extern const sc_string_i String;
```

| Function | Description |
|----------|-------------|
| `length(string)` | Returns the length of a string |
| `copy(string)` | Creates a copy of a string |
| `dupe(const char*)` | Duplicates a C-string |
| `concat(string, string)` | Concatenates two strings |
| `format(string, ...)` | Creates formatted string (printf-style) |
| `compare(string, string)` | Compares two strings |
| `to_array(string)` | Returns char array copy |
| `dispose(string)` | Frees string allocation |

### StringBuilder Interface

```c
extern const sc_stringbuilder_i StringBuilder;
```

| Function | Description |
|----------|-------------|
| `new(size_t)` | Creates with initial capacity |
| `snew(string)` | Creates from existing string |
| `append(sb, string)` | Appends string to buffer |
| `appendf(sb, string, ...)` | Appends formatted string |
| `appendl(sb, string)` | Appends string + newline |
| `lappends(sb, string)` | Appends newline + string |
| `lappendf(sb, string, ...)` | Appends newline + formatted |
| `clear(sb)` | Resets buffer to empty |
| `toString(sb)` | Returns new string (caller disposes) |
| `toStream(sb, FILE*)` | Writes to file stream |
| `length(sb)` | Returns current character count |
| `capacity(sb)` | Returns total buffer capacity |
| `setCapacity(sb, size_t)` | Adjusts buffer capacity |
| `dispose(sb)` | Frees StringBuilder |

## Documentation

- **[Implementation Report](docs/IMPLEMENTATION_REPORT.md)** - Complete implementation details
- **[Memory Compatibility](docs/MEMORY_COMPAT.md)** - Memory compatibility testing guide
- **[Building](BUILDING.md)** - Bash Build System documentation

## Testing

```bash
# Run all tests
ctest string
ctest stringbuilder

# Memory leak checking
ctest string --valgrind
```

**Test Coverage**: 7 String tests + 10 StringBuilder tests = 17 tests, all passing

### Manual Sanity Check

`test/manual/test_text_memory_compat.c` is a **manual-only** sanity check that verifies sigma.text works with sigma.memory's scoped allocations. It can't run via BBS due to linking conflicts (requires sigma.memory.o instead of sigma.core.alloc.o).

**When to run:** After major memory management refactoring.  
**How to run:** See [docs/MEMORY_COMPAT.md](docs/MEMORY_COMPAT.md)

**Note:** Compatibility is already guaranteed by the Allocator abstraction - this test is purely for verification.

## Directory Structure

- `src/` - Source implementation (strings.c)
- `include/` - Public header files (strings.h)
- `test/` - Test suites with SigmaTest
- `build/` - Build artifacts
- `package/` - Packaged artifacts
- `logs/` - Test and build logs
- `docs/` - Documentation

## License

This project is licensed under the GNU General Public License v3.0 - see the [LICENSE](LICENSE) file for details.

## Version History

### v1.0.0 (February 14, 2026)
- Initial release
- String interface (8 operations)
- StringBuilder interface (14 operations)
- Standalone operation with sigma.core.alloc
- Memory layout compatible with farray
- 17 automated tests, 100% pass rate
- Full valgrind validation (0 leaks)

---

**Part of the SigmaCore Project**  
**Author**: David Boarman (BadKraft)  
**Copyright**: © 2026 QuantumOverride [Q|]
