# Developer Project Review — Graphite Style

## 1) How to Think About This System

The Jansson C++ JSON Library is designed around the principle of **immutable value semantics with shared ownership**. Think of it as a smart-pointer-based JSON manipulation system where:

- **JsonValuePtr** is your primary handle to any JSON data
- **Type safety** is enforced both at compile-time and runtime
- **Memory management** is automatic through RAII patterns
- **Operations** are chainable and fluent when appropriate
- **Error handling** is exception-based with strong guarantees

The mental model is: *"I have smart pointers to JSON values that I can manipulate safely without worrying about memory or type correctness."*

## 2) Codebase Mental Model

```mermaid
graph TD
    A[Your Code] --> B[JsonValuePtr]
    B --> C[JsonValue Hierarchy]
    C --> D[JsonObject]
    C --> E[JsonArray]
    C --> F[JsonPrimitive]
    
    B --> G[Smart Pointer Magic]
    G --> H[Automatic Cleanup]
    G --> I[Reference Counting]
    
    J[Factory Functions] --> B
    K[Fluent Builders] --> B
    L[Parsing] --> B
    
    style A fill:#f9f9f9
    style B fill:#4A90E2
    style C fill:#7ED321
    style D fill:#7ED321
    style E fill:#7ED321
    style F fill:#7ED321
    style G fill:#F5A623
    style H fill:#F5A623
    style I fill:#F5A623
    style J fill:#4A90E2
    style K fill:#4A90E2
    style L fill:#4A90E2
```

**Key Mental Shifts:**
1. **Everything is a JsonValuePtr** - Don't work with raw JsonValue objects
2. **Types are checked twice** - Compile-time (C++ types) and runtime (JSON types)
3. **Memory is automatic** - No new/delete, no manual cleanup
4. **Exceptions are expected** - Plan for them in your error handling
5. **Building is fluent** - Chain operations for readability

## 3) Entry Points & Lifecycles

### Primary Entry Points

```cpp
// 1. Factory Functions (Most Common)
auto str = jasson_string("Hello");
auto num = jasson_integer(42);
auto obj = jasson_object();
auto arr = jasson_array();

// 2. Parsing from Strings
auto json = JsonLoader::loads(json_string);

// 3. Parsing from Files
auto json = JsonLoader::load_file(filename);

// 4. Fluent Builders (Modern Approach)
auto person = object_builder()
    .add("name", "John")
    .add("age", 30)
    .build();

// 5. Literal Operators (Cute but Optional)
auto json_str = "Hello"_json;
auto json_num = 42_json;
```

### Object Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Created: Factory/Parser
    Created --> Referenced: Copy/Assign
    Referenced --> Modified: Mutable Ops
    Modified --> Referenced: Done Modifying
    Referenced --> Destroyed: Scope Exit
    Modified --> Destroyed: Scope Exit
    
    state Created {
        [*] --> Initializing: Constructor
        Initializing --> Ready: Return Ptr
    }
    
    state Referenced {
        [*] --> SingleRef
        SingleRef --> MultiRef: Copy Constructor
        MultiRef --> SingleRef: Destructor
    }
    
    state Modified {
        [*] --> Adding
        Adding --> Adding: More Operations
        Adding --> Done: Build Complete
    }
```

## 4) Key Modules Explained

### json_value.hpp - The Foundation
**What it contains:** Core type hierarchy and value manipulation
**Key classes:** `JsonValue`, `JsonObject`, `JsonArray`, `JsonValuePtr`
**When to use:** Always - this is included by everything

```cpp
// Key patterns from this module:
auto value = JsonValuePtr;  // Your main handle
value->is_object();         // Type checking
value->as_object();         // Type conversion
value->to_string();         // Serialization
```

### json_factory.hpp - Object Creation
**What it contains:** Factory functions for all JSON types
**Key functions:** `jasson_string()`, `jasson_object()`, `jasson_array()`
**When to use:** Creating JSON from scratch

```cpp
// Factory pattern examples:
auto str = jasson_string("text");
auto obj = jasson_object();
auto arr = jasson_array();
auto num = jasson_integer(42);
auto real = jasson_real(3.14);
auto bool_val = jasson_true();
auto null_val = jasson_null();
```

### json_builder.hpp - Fluent Construction
**What it contains:** Modern builder pattern for JSON construction
**Key classes:** `ObjectBuilder`, `ArrayBuilder`
**When to use:** Building complex JSON programmatically

```cpp
// Fluent building pattern:
auto company = object_builder()
    .add("name", "TechCorp")
    .add("founded", 2010)
    .add("departments", array_builder()
        .add(object_builder()
            .add("name", "Engineering")
            .add("budget", 1000000))
        .add(object_builder()
            .add("name", "Sales")
            .add("budget", 500000))
        .build())
    .build();
```

### json_loader.hpp - Parsing JSON
**What it contains:** JSON parsing from strings and files
**Key classes:** `JsonLoader`
**When to use:** Converting JSON text to objects

```cpp
// Parsing patterns:
auto json1 = JsonLoader::loads(json_string);
auto json2 = JsonLoader::load_file("data.json");
```

### json_dumper.hpp - Serializing JSON
**What it contains:** JSON serialization to strings and files
**Key classes:** `JsonDumper`
**When to use:** Converting objects to JSON text

```cpp
// Serialization patterns:
std::string compact = JsonDumper::dumps(json);
std::string pretty = JsonDumper::dumps(json, true);
JsonDumper::dump_file(json, "output.json", true);
```

## 5) Module Interactions & Dependencies

```mermaid
graph TD
    A[Your Application] --> B[Which Approach?]
    
    B -->|Building New JSON| C[Use Factory Functions]
    B -->|Complex Construction| D[Use Fluent Builders]
    B -->|Parsing Existing| E[Use JsonLoader]
    B -->|Need to Output| F[Use JsonDumper]
    
    C --> G[json_factory.hpp]
    D --> H[json_builder.hpp]
    E --> I[json_loader.hpp]
    F --> J[json_dumper.hpp]
    
    G --> K[json_value.hpp]
    H --> K
    I --> K
    J --> K
    
    K --> L[Standard Library]
    
    style A fill:#f9f9f9
    style B fill:#4A90E2
    style C fill:#7ED321
    style D fill:#7ED321
    style E fill:#7ED321
    style F fill:#7ED321
    style G fill:#7ED321
    style H fill:#7ED321
    style I fill:#7ED321
    style J fill:#7ED321
    style K fill:#4A90E2
    style L fill:#F5A623
```

**Dependency Rules:**
1. **Always include jasson.hpp** - It pulls in everything you need
2. **Never include individual headers** - Let the main header manage dependencies
3. **Use JsonValuePtr consistently** - Don't work with raw pointers
4. **Check types before converting** - Use `is_*()` methods before `as_*()`

## 6) Configuration & Runtime Behavior

### Build Configuration
```cmake
# CMakeLists.txt pattern
find_package(Jansson REQUIRED)
target_link_libraries(your_app PRIVATE jansson)
set_target_properties(your_app PROPERTIES CXX_STANDARD 20)
```

### Runtime Configuration
```cpp
// No runtime configuration needed - it's header-only!
#include "jasson.hpp"
using namespace jasson;  // Optional but recommended
```

### Memory Behavior
```cpp
// Memory is automatic - but understand the patterns:
{
    auto obj = jasson_object();  // Creates shared_ptr
    {
        auto copy = obj;         // Shares ownership
        // Both point to same object
    }
    // copy destroyed, obj still valid
}
// obj destroyed, memory freed
```

### Exception Behavior
```cpp
try {
    auto json = JsonLoader::loads(invalid_json);
} catch (const std::exception& e) {
    // Parsing failed - handle gracefully
    std::cerr << "JSON parsing failed: " << e.what() << std::endl;
}
```

## 7) Developer Guidelines & Pitfalls

### ✅ DO:
1. **Always use JsonValuePtr** - Never work with raw JsonValue*
2. **Check types before converting** - `if (value->is_object()) { auto obj = value->as_object(); }`
3. **Use factory functions** - They're safer and more readable
4. **Handle exceptions** - JSON operations can throw
5. **Use fluent builders** - They're more readable for complex structures
6. **Prefer pretty printing** - During development for debugging

### ❌ DON'T:
1. **Don't use raw pointers** - No `new JsonObject()`
2. **Don't forget type checking** - `as_object()` on non-object will throw
3. **Don't ignore exceptions** - Always wrap JSON operations in try-catch
4. **Don't manually delete** - Let RAII handle cleanup
5. **Don't assume types** - Always verify with `is_*()` methods
6. **Don't nest too deeply** - Complex shared_ptr graphs can be problematic

### Common Pitfalls:

#### Pitfall 1: Type Assumptions
```cpp
// WRONG - Will throw if not an object
auto obj = value->as_object();
obj->add("key", "value");

// RIGHT - Check first
if (value->is_object()) {
    auto obj = value->as_object();
    obj->add("key", "value");
}
```

#### Pitfall 2: Memory Leaks in Loops
```cpp
// WRONG - Potential leak in exception scenario
for (const auto& item : items) {
    auto obj = jasson_object();
    obj->add("data", item);  // Could leak if add() throws
}

// RIGHT - RAII handles cleanup
for (const auto& item : items) {
    try {
        auto obj = jasson_object();
        obj->add("data", item);
    } catch (...) {
        // Handle error, but no leak
    }
}
```

#### Pitfall 3: Deep Nesting Performance
```cpp
// AVOID - Deep nesting creates complex shared_ptr graphs
auto deeply_nested = object_builder()
    .add("level1", object_builder()
        .add("level2", object_builder()
            .add("level3", object_builder()
                // ... many levels
            .build())
        .build())
    .build())
.build();

// PREFER - Flatten when possible or build incrementally
```

## 8) Suggested Reading Order

### For New Contributors:
1. **Start with the demo** - `demo/json_demo.cpp` shows all features
2. **Read json_value.hpp** - Understand the core type system
3. **Study factory functions** - Learn the creation patterns
4. **Try fluent builders** - Modern C++ approach
5. **Look at test examples** - See real usage patterns

### For Integration:
1. **Check your compiler** - Ensure C++20 support
2. **Include jasson.hpp** - Single header approach
3. **Start with parsing** - If you have existing JSON
4. **Use factory functions** - For building new JSON
5. **Add error handling** - Wrap operations in try-catch

### For Advanced Usage:
1. **Study memory patterns** - Understand shared_ptr behavior
2. **Benchmark performance** - Test with your data sizes
3. **Review exception safety** - Understand strong guarantees
4. **Consider thread safety** - Plan for concurrent access
5. **Profile compilation** - Header-only impact on build times

## 9) Glossary

- **JsonValuePtr**: Smart pointer to any JSON value (your main handle)
- **RAII**: Resource Acquisition Is Initialization - automatic cleanup
- **Fluent API**: Chainable method calls for readable construction
- **Factory Function**: Standalone function that creates objects (jasson_string, etc.)
- **Literal Operator**: C++ operator that converts literals to JSON (_json suffix)
- **Type Safety**: Compile-time and runtime verification of data types
- **Exception Safety**: Guarantees about program state after exceptions
- **Header-Only**: Library implemented entirely in header files

## 10) Diagram Legend & Severity Key

### Color Conventions
- **Gray (#f9f9f9)**: User Code / External Systems
- **Blue (#4A90E2)**: Entry Points / Public APIs
- **Green (#7ED321)**: Core Library Components
- **Orange (#F5A623)**: Infrastructure / Memory Management

### Severity Tags (from Architecture Review)
- **[CRITICAL]**: Existential threats (none identified)
- **[HIGH]**: Serious risks (Memory complexity, Exception boundaries)
- **[MEDIUM]**: Material concerns (Header-only impact, C++20 requirement)
- **[LOW]**: Minor improvements (Testing gaps, Documentation)

Remember: This is a well-designed library that follows modern C++ practices. The main challenges are understanding the shared_ptr memory model and respecting the type safety boundaries. When in doubt, check types first, handle exceptions always, and let RAII do the cleanup.
