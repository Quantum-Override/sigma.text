# SigmaCore AI Coding Guidelines

## Architecture Overview
SigmaCore is a modern C library using **interface-based architecture** with global const interface instances. All _public_ functionality is accessed through interfaces like `String`, `StringBuilder`, etc. Types are opaque pointers for encapsulation.

## Development Philosophy

Use TDD (Test-Driven Development) for all feature implementations:
1. Identify requirements
2. Write a test for each requirement
3. Implement a passing function to satisfy the test
4. Move on to the next test

**Gateway**: when working with allocations, always use `--valgrind` in the `ctest` command to ensure we have not started leaking memory.

If resolving a bug in a complex function, atomize the function to allow for micro-testing the individual concerns. Then, provide invariants to stress the solution and poke it for weaknesses.

## Core Patterns

### Interface Usage
```c
// Use global interfaces for string operations
string str = String.dupe("Hello");
string result = String.concat(str, " World");
string_builder sb = StringBuilder.new(64);

// Always dispose resources explicitly
String.dispose(str);
String.dispose(result);
StringBuilder.dispose(sb);
```

### Type Definitions
From "`usr/include/sigma.core/types.h`"
```c
typedef void *object;
typedef uintptr_t addr;
typedef int64_t integer;
typedef char *string;
typedef size_t usize;
typedef uint8_t byte;
typedef int8_t sbyte;

// empty addr
#define ADDR_EMPTY ((addr)0)
// size of addr
#define ADDR_SIZE sizeof(addr)

// OK/ERR
#define OK 0
#define ERR -1

#ifndef __bool_true_false_are_defined
#define __bool_true_false_are_defined 1

#define bool _Bool
#define true 1
#define false 0

#endif
```

## Build & Test Workflow

### Building
Documentation: **BUILDING.md**
```bash
cbuild compile    # Compile sources
cpack text       # Package library
cbuild --help    # Additional targets
```

### Testing Framework
```c
// SigmaTest patterns
void test_example(void) {
    string str = String.dupe("test");
    Assert.isNotNull(str, "String allocation should succeed");
    String.dispose(str);
}

// Test files: test/test_*.c
// Logs: logs/test_*.log

// execute tests
ctest string           // Run string tests
ctest stringbuilder    // Run StringBuilder tests
ctest string --valgrind // Run with memory leak checking
```

## Code Organization

### File Structure
- `include/` - Public headers with interfaces
- `src/` - Implementation files
- `test/` - Test suites using SigmaTest
- `docs/` - Documentation

### Include Patterns
```c
// For string utilities
#include <sigma.text/strings.h>
#include <sigma.core/alloc.h>
```

### Implementation Files
- Each interface has corresponding .c file in `src/`
- Global interface instances defined at end of implementation
- Forward declarations for internal functions
- Doxygen-style documentation comments

### File Organization Patterns

#### Header Files (.h)
```c
/*
 * SigmaCore - sigma.text
 * Copyright (c) 2026 David Boarman (BadKraft) and contributors
 * QuantumOverride [Q|]
 * ----------------------------------------------
 * Licensed under GPL v3
 * ----------------------------------------------
 * File: filename.h
 * Description: Brief description of the module
 */
#pragma once

// Includes (system first, then local)
#include <stdbool.h>
#include <stddef.h>
#include <sigma.core/types.h>

// Forward struct declarations (for opaque types)
typedef struct module_name_s *module_name;

// Interface definitions
typedef struct sc_module_i {
    // function pointers
} sc_module_i;

extern const sc_module_i Module;
```

#### Source Files (.c)
```c
/*
 * SigmaCore - sigma.text
 * Copyright (c) 2026 David Boarman (BadKraft) and contributors
 * QuantumOverride [Q|]
 * ----------------------------------------------
 * Licensed under GPL v3
 * ----------------------------------------------
 * File: filename.c
 * Description: Implementation of module_name
 */

// Includes
#include "strings.h"
#include <sigma.core/alloc.h>

// Grouped forward declarations
// API functions
static return_type api_function(param_type param);

// Helper/utility functions
static return_type helper_function(param_type param);

// Opaque struct definitions
struct module_name_s {
    // private fields
};

// API function definitions
return_type api_function(param_type param) {
    // implementation
}

// API interface definition
const sc_module_i Module = {
    .function = api_function,
    // ...
};

// Helper/utility function definitions
static return_type helper_function(param_type param) {
    // implementation
}
```

## Development Conventions

### Naming
- Functions: `InterfaceName.method_name`
- Types: `sc_type_name` for structs, `type_name` for typedefs
- Files: lowercase with underscores
- Constants: `SC_CONSTANT_NAME`

### Error Handling
- Return `NULL` for allocation failures
- Return `-1` for errors, `0` for success
- No exceptions - check return values
- Assert in debug builds for programming errors

### Coding Standards
- **No macros unless defining constants** - avoid function-like macros, control flow macros, etc.
- Use inline functions or static helpers instead of macros for code reuse
- Use `goto` for error cleanup and exit paths only (no `return` in middle of function)
```c
object fn(...) {
   // fast path work
   if (error)
      goto cleanup;
   // ...
cleanup:
   // cleanup path
exit:
   return NULL;
}
```

### Documentation
- Doxygen comments on all public interfaces
- `@brief` for short descriptions
- `@param` and `@return` for parameters/return values

### Function Decomposition
- **Target size**: Keep functions to 30-40 lines for readability (fits single page without scrolling)
- **Break down monolithic functions** by extracting logical units into helper functions
- **Helper functions**: Use `static` for file-local helpers, place in "Helper/utility function definitions" section
- **Naming**: Helper functions use descriptive names, often prefixed with module name

## Key Files to Reference
- `sigma.core/types.h` - Basic type definitions
- `src/strings.c` - String implementation example
- `test/test_string.c` - Testing patterns
- `BUILDING.md` - Build system documentation
- `README.md` - Usage examples
