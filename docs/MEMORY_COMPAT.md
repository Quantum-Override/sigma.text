# Memory Compatibility Testing

## Overview

sigma.text is compatible with both `sigma.core.alloc` (minimal allocator) and `sigma.memory` (full memory management system) because it consistently uses the `Allocator` interface throughout:

```c
// All sigma.text allocations use:
Allocator.alloc(size)
Allocator.dispose(ptr)
```

Both allocator implementations provide the same interface, guaranteeing compatibility without modification.

## Automated Testing

**BBS v0.3.0+** supports per-test dependency overrides via `TEST_REQUIRES` and `TEST_INCLUDES`.

### Running the Compatibility Test

```bash
ctest text_memory_compat
```

This test verifies sigma.text works correctly when linked with sigma.memory instead of sigma.core.alloc.

### Configuration

In `config.sh`:

```bash
# Per-test dependency overrides (BBS v0.3.0+)
declare -A TEST_REQUIRES=(
    ["text_memory_compat"]="sigma.collections sigma.memory"
)

declare -A TEST_INCLUDES=(
    ["text_memory_compat"]="-I../sigma.memory/include"
)
```

## Why Compatibility is Guaranteed

1. **Interface Abstraction**: sigma.text never calls `malloc`/`free` directly
2. **Consistent API**: All allocations go through `Allocator.alloc/dispose`
3. **No Implementation Dependencies**: Code doesn't depend on specific allocator behavior
4. **Runtime Polymorphism**: Allocator implementation selected at link time

## Test Coverage

The compatibility test verifies:
- Basic string operations (concat, compare)
- StringBuilder functionality  
- String duplication
- Format operations
- Multiple allocations/disposals

All tests pass with both allocator implementations.

## Memory Layout Compatibility

The `string_buffer_s` structure in strings.c uses an farray-compatible memory layout:

```c
struct string_buffer_s {
    char *data;      // Pointer to character buffer
    size_t capacity; // Total allocated capacity
    size_t length;   // Current string length
};
```

This ensures future StringIterator implementations can use farray iteration patterns while maintaining independence from sigma.collections.
