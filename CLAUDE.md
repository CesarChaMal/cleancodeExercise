# CLAUDE.md - AI Assistant Guide

> Comprehensive guide for AI assistants working with the Clean Code Exercise repository

## Project Overview

This is a **Java educational repository** demonstrating progressive refactoring from legacy procedural code to modern, functional, type-safe architecture. It contains 7 versions of the same order processing system, each representing a different stage of refactoring maturity.

**Project Type:** Maven-based Java project
**Language Version:** Java 24+
**Primary Purpose:** Educational/demonstrative codebase showcasing clean code principles
**Recommended Version:** v7 (with generics) for production patterns

## Codebase Structure

```
/home/user/cleancodeExercise/
├── pom.xml                                 # Maven build configuration (Java 24, JUnit 5)
├── README.md                               # User-facing documentation
├── CLAUDE.md                               # This file - AI assistant guide
├── .gitignore                              # Standard Java/Maven ignore patterns
└── src/
    ├── main/java/com/cleancode/exercise/
    │   ├── original/                       # v1: Baseline with magic numbers & flags
    │   ├── refactor_good/                  # v2: Enums, better naming
    │   ├── refactor_better/                # v3: Strategy pattern + DI
    │   ├── refactor_better_with_decorator/ # v4: Decorator pattern
    │   ├── refactor_better_with_decorator_functional/  # v5: Functional interfaces
    │   ├── refactor_better_with_decorator_functional_with_java_latest_features/  # v6: Records, virtual threads
    │   └── refactor_better_with_decorator_functional_with_java_latest_features_and_generics/  # v7: Generic utilities
    └── test/java/com/cleancode/exercise/
        └── [mirrors main structure]
```

### Key Characteristics

- **No external runtime dependencies** (only JUnit 5 for testing)
- **Self-contained examples** - each version is independent
- **Educational focus** - code prioritizes clarity over production concerns
- **Maven standard layout** - follows Maven conventions strictly

## Architecture & Design Patterns

### Patterns by Version

| Version | Primary Patterns | Key Classes/Concepts |
|---------|-----------------|---------------------|
| v1 | Anti-patterns | `OrderProcessor` with magic numbers |
| v2 | Enums, Clean Code Basics | `OrderType` enum, better naming |
| v3 | Strategy, Dependency Injection | `Order` interface, polymorphism |
| v4 | Decorator | `EmailConfirmationOrder`, composition |
| v5 | Functional Decorator, Higher-Order Functions | `@FunctionalInterface Order`, lambdas |
| v6 | Modern Java (Records, Virtual Threads) | `Customer` record, async operations |
| v7 | Generics, Type-Safe Pipelines | `DecoratorRegistries<K,T>`, `Pipelines` |

### Core Architectural Principles

1. **Progressive Enhancement** - Each version builds on previous concepts without breaking changes
2. **SOLID Compliance** - All versions (v3+) demonstrate SOLID principles
3. **Functional Composition** - v5+ use functional programming patterns
4. **Type Safety** - v7 uses bounded generics for compile-time guarantees
5. **Separation of Concerns** - Cross-cutting concerns (logging, timing, email) separated from core logic

### Key Design Elements in v7 (Production Pattern)

```java
// Functional interface with composition support
@FunctionalInterface
public interface Order {
    void process(String customerName);
    default Order andThen(Order after) { ... }
}

// Generic decorator registries
public record DecoratorRegistries<K extends Enum<K>, T>(...) {
    public static DecoratorRegistries<DecoratorType, Order> simple(...) { ... }
    public static DecoratorRegistries<RichDecoratorType, RichOrder> rich(...) { ... }
}

// Type-safe pipeline utilities
public static <K extends Enum<K>, T> T threeStage(
    T base, DecoratorRegistries<K, T> regs, K stage1, K stage2, K stage3
) { ... }
```

## Build & Development Workflow

### Prerequisites

- Java 24+ (project uses latest Java features)
- Maven 3.8+
- No IDE required, but IntelliJ IDEA/VS Code recommended

### Common Commands

```bash
# Clean build (skip tests for speed)
mvn clean package -DskipTests

# Run tests for all versions
mvn test

# Run specific test class
mvn test -Dtest=FunctionalAndDecoratorLatestFeaturesAndGenericsTest

# Build without cleaning
mvn package -DskipTests

# Run a specific version's Main class
java -cp target/classes com.cleancode.exercise.refactor_better_with_decorator_functional_with_java_latest_features_and_generics.Main

# Run v7 (recommended)
java -cp target/classes com.cleancode.exercise.refactor_better_with_decorator_functional_with_java_latest_features_and_generics.Main
```

### Git Workflow

- **Main development branch:** `claude/claude-md-mhy2177h39i3pdkz-01HH7yaJHCAazHbcxkkv6snk`
- **Commit style:** Imperative mood, concise ("Add feature X", "Fix bug in Y")
- **Recent commits:** Focus on small refactors and documentation updates

### Build Outputs

- **Compiled classes:** `target/classes/`
- **Test classes:** `target/test-classes/`
- **Build artifacts:** `target/cleancodeExercise-0.1-SNAPSHOT.jar`

## Coding Conventions

### Java Style

1. **Package Naming:** Lowercase, descriptive (e.g., `refactor_better_with_decorator_functional`)
2. **Class Naming:** PascalCase, noun-based (`Order`, `EmailService`, `OrderProcessor`)
3. **Interface Naming:** Same as classes, no "I" prefix
4. **Method Naming:** camelCase, verb-based (`process`, `sendConfirmation`, `andThen`)
5. **Functional Interfaces:** Annotated with `@FunctionalInterface`
6. **Records:** Used for immutable data (v6+): `Customer`, `DecoratorRegistries`

### Code Organization

```java
// Typical class structure (v7 example)
package com.cleancode.exercise.refactor_better_with_decorator_functional_with_java_latest_features_and_generics;

import statements...

@FunctionalInterface  // If applicable
public interface/class Name {
    // 1. Constants (if any)
    // 2. Abstract/functional method
    // 3. Default/concrete methods
    // 4. Static factory methods
    // 5. Private helpers
}
```

### Important Patterns

1. **Functional Interfaces** - Single abstract method with composition support
2. **Factory Methods** - Static `of()`, `from()` methods for creation
3. **Immutability** - Records and final fields preferred
4. **No Nulls** - Avoid null returns; use Optional or empty implementations
5. **Descriptive Names** - Self-documenting code over comments

## Testing Strategy

### Test Structure

```
src/test/java/com/cleancode/exercise/
└── [version_package]/
    └── [Version]Test.java
```

### Testing Patterns

```java
class FunctionalAndDecoratorLatestFeaturesAndGenericsTest {
    private ByteArrayOutputStream out;

    @BeforeEach
    void setUp() {
        out = new ByteArrayOutputStream();
        System.setOut(new PrintStream(out));
    }

    @AfterEach
    void tearDown() {
        System.setOut(originalOut);
    }

    @Test
    void descriptive_test_name_with_underscores() {
        // Arrange - setup
        Order order = OrderFactory.from(OrderType.REGULAR);

        // Act - execute
        order.process("Alice");

        // Assert - verify
        assertTrue(out.toString().contains("Processing"));
    }
}
```

### Key Testing Techniques

1. **Output Capture** - Use `ByteArrayOutputStream` to capture System.out
2. **Test Naming** - Use underscores for readability (`factory_handlesConcreteOrders`)
3. **AAA Pattern** - Arrange, Act, Assert
4. **JUnit 5** - Modern `@Test`, `@BeforeEach`, `@AfterEach` annotations
5. **Assertion Style** - Static imports from `org.junit.jupiter.api.Assertions`

### Test Coverage Goals

- Each version has corresponding test class
- Tests verify both core logic and decorator composition
- Tests validate output contains expected strings
- No mocking framework used (simple System.out capture)

## Version Progression Guide

### When Working with Specific Versions

**v1 (original)** - DO NOT modify unless demonstrating anti-patterns
**v2 (refactor_good)** - Simple improvements only
**v3 (refactor_better)** - First "proper" architecture; good for OO teams
**v4 (with_decorator)** - Adds cross-cutting concerns; good for explicit patterns
**v5 (functional)** - Functional programming introduction; requires lambda comfort
**v6 (latest_features)** - Modern Java showcase; demonstrates records & virtual threads
**v7 (with_generics)** - **PREFERRED for modifications** - production-ready patterns

### Adding Features

When asked to add features, **default to v7** unless user specifies otherwise:

```java
// Example: Adding new decorator type in v7
// 1. Add enum value to DecoratorType or RichDecoratorType
// 2. Add decorator function to DecoratorStrategies
// 3. Register in DecoratorRegistries factory method
// 4. Use in Main via Pipelines utility
```

### Cross-Version Consistency

If modifying multiple versions:
1. Maintain conceptual equivalence across versions
2. v1-v2 should remain intentionally flawed (educational)
3. v3+ should maintain architectural consistency
4. v7 should be most complete implementation

## Key Concepts for AI Assistants

### Understanding the Domain

This is an **order processing system** abstraction:
- **Order** - Core abstraction for processing customer orders
- **OrderType** - REGULAR, RUSH, UNKNOWN
- **Customer** - Name and email (v6+ use record)
- **Cross-cutting concerns** - Logging, timing, email confirmation, retry logic

### File Naming Patterns

```
[OrderType]Order.java         # Concrete strategies (RegularOrder, RushOrder)
Order.java                     # Core interface/functional interface
Orders.java                    # Utility class with decorator factories
OrderFactory.java              # Factory for runtime strategy selection
OrderAdapters.java             # Adapters between Order and RichOrder
OrderProcessor.java            # v1-v3 processor class (deprecated in v5+)
EmailService.java              # Email abstraction
DecoratorRegistries.java       # Generic registry pattern (v7)
Pipelines.java                 # Generic pipeline utilities (v7)
Main.java                      # Runnable demonstration
```

### Code Reading Tips

1. **Start with Main.java** in target version to understand usage
2. **Read interfaces first** (Order, RichOrder) to understand contracts
3. **Check factory classes** to see available strategies
4. **Examine decorator utilities** (Orders, RichDecorators) for composition patterns
5. **Review Pipelines/Registries** for generic assembly patterns (v7)

### Common Misunderstandings

❌ **WRONG:** "This is a production e-commerce system"
✅ **CORRECT:** "This is an educational demonstration of refactoring patterns"

❌ **WRONG:** "We should add database persistence"
✅ **CORRECT:** "We should demonstrate the pattern with in-memory examples"

❌ **WRONG:** "v1 has bugs that need fixing"
✅ **CORRECT:** "v1 intentionally demonstrates anti-patterns; improvements go in v2+"

## Common Development Tasks

### Adding a New Order Type

```bash
# Example: Adding PriorityOrder to v7

# 1. Add enum value
# File: OrderType.java
enum OrderType { REGULAR, RUSH, PRIORITY, UNKNOWN }

# 2. Create implementation
# File: PriorityOrder.java
public class PriorityOrder implements Order {
    @Override
    public void process(String customer) {
        System.out.println("⚡ PRIORITY processing for " + customer);
    }
}

# 3. Update factory
# File: OrderFactory.java
public static Order from(OrderType type) {
    return switch(type) {
        case REGULAR -> new RegularOrder();
        case RUSH -> new RushOrder();
        case PRIORITY -> new PriorityOrder();
        case UNKNOWN -> new UnknownOrder();
    };
}

# 4. Add test
# File: FunctionalAndDecoratorLatestFeaturesAndGenericsTest.java
@Test
void factory_handlesPriorityOrders() {
    Order order = OrderFactory.from(OrderType.PRIORITY);
    order.process("Bob");
    assertTrue(out.toString().contains("PRIORITY"));
}
```

### Adding a New Cross-Cutting Concern (Decorator)

```bash
# Example: Adding audit logging to v7

# 1. Add enum value
# File: DecoratorType.java
enum DecoratorType { LOGGING, TIMING, AUDIT, EMAIL_SYNC, EMAIL_ASYNC, NONE }

# 2. Add strategy function
# File: DecoratorStrategies.java
public static UnaryOperator<Order> audit(PrintStream out) {
    return order -> customer -> {
        out.println("[AUDIT] Processing started for " + customer);
        order.process(customer);
        out.println("[AUDIT] Processing completed for " + customer);
    };
}

# 3. Register in factory
# File: DecoratorRegistries.java
public static DecoratorRegistries<DecoratorType, Order> simple(...) {
    Map<DecoratorType, UnaryOperator<Order>> basic = Map.of(
        LOGGING, DecoratorStrategies.logging(out),
        TIMING, DecoratorStrategies.timing(out),
        AUDIT, DecoratorStrategies.audit(out),
        NONE, identity()
    );
    // ... rest of implementation
}

# 4. Use in Main
Order pipeline = Pipelines.build(
    baseOrder,
    registries.basic(),
    LOGGING, AUDIT, TIMING
);
```

### Running Specific Tests

```bash
# Run all tests
mvn test

# Run tests for specific version
mvn test -Dtest=FunctionalAndDecoratorLatestFeaturesAndGenericsTest

# Run single test method
mvn test -Dtest=FunctionalAndDecoratorLatestFeaturesAndGenericsTest#factory_handlesConcreteOrders

# Run tests with output
mvn test -Dtest=FunctionalAndDecoratorLatestFeaturesAndGenericsTest -X
```

### Verifying Changes

```bash
# Full build and test cycle
mvn clean test

# Build and run v7
mvn clean package -DskipTests
java -cp target/classes com.cleancode.exercise.refactor_better_with_decorator_functional_with_java_latest_features_and_generics.Main

# Check compilation only
mvn clean compile
```

## Important Constraints & Guidelines

### What AI Assistants Should AVOID

1. ❌ **Adding external dependencies** - Project is intentionally minimal
2. ❌ **Modifying v1 to "fix" it** - v1 demonstrates anti-patterns intentionally
3. ❌ **Breaking version independence** - Each version should remain self-contained
4. ❌ **Adding production features** - Keep focus on educational patterns
5. ❌ **Complex frameworks** - No Spring, Hibernate, etc. (educational simplicity)
6. ❌ **Changing Java version** - Java 24+ is required for latest features

### What AI Assistants Should PREFER

1. ✅ **Work in v7** by default for new features
2. ✅ **Maintain consistency** across similar versions
3. ✅ **Follow existing patterns** - use established naming, structure
4. ✅ **Add tests** for any new functionality
5. ✅ **Keep it simple** - prioritize clarity over cleverness
6. ✅ **Document patterns** - explain why, not just what

## Quick Reference

### File Location Patterns

```bash
# Main source for version X
src/main/java/com/cleancode/exercise/[version_name]/

# Tests for version X
src/test/java/com/cleancode/exercise/[version_name]/

# Run Main for version X
java -cp target/classes com.cleancode.exercise.[version_name].Main
```

### Key Classes by Concern

| Concern | v3-v4 | v5 | v6-v7 |
|---------|-------|-------|--------|
| Core abstraction | `Order` (interface) | `Order` (@FunctionalInterface) | `Order` (@FunctionalInterface) |
| Strategy creation | Constructor | `Order.of()` | `OrderFactory.from()` |
| Decoration | Explicit classes | `andThen()` | `Orders.*()` + `Pipelines.*()` |
| Email | `EmailService` | `EmailService` | `EmailService` + `AsyncEmailSender` |
| Composition | Manual | `andThen()` | `DecoratorRegistries` + `Pipelines` |

### Maven Commands Quick Reference

```bash
mvn clean                    # Clean build artifacts
mvn compile                  # Compile main sources
mvn test-compile             # Compile test sources
mvn test                     # Run all tests
mvn package                  # Build JAR
mvn clean package -DskipTests  # Fast build
```

## Understanding Package Names

The long package names are intentional and descriptive:

- `original` - Baseline anti-patterns
- `refactor_good` - Basic cleanup
- `refactor_better` - Proper architecture starts here
- `refactor_better_with_decorator` - Adds decorator pattern
- `refactor_better_with_decorator_functional` - Functional programming
- `refactor_better_with_decorator_functional_with_java_latest_features` - Modern Java
- `refactor_better_with_decorator_functional_with_java_latest_features_and_generics` - Full type safety

These names serve as documentation of the refactoring journey.

## Working with Git

### Current Branch

```bash
# Development branch (as of this session)
claude/claude-md-mhy2177h39i3pdkz-01HH7yaJHCAazHbcxkkv6snk

# Check current status
git status

# Stage and commit
git add .
git commit -m "Descriptive message"

# Push to remote
git push -u origin claude/claude-md-mhy2177h39i3pdkz-01HH7yaJHCAazHbcxkkv6snk
```

### Commit Message Style

Based on recent commits:
- "Small refactor."
- "Update to the README."
- "Update."

Keep messages concise and descriptive in imperative mood.

## Troubleshooting Common Issues

### Compilation Errors

```bash
# Java version mismatch
java -version  # Must be 24+
export JAVA_HOME=/path/to/java24

# Clean build
mvn clean compile

# Force update dependencies
mvn clean install -U
```

### Test Failures

```bash
# Run with verbose output
mvn test -X

# Run single test
mvn test -Dtest=ClassName#methodName

# Skip tests temporarily
mvn package -DskipTests
```

### Runtime Issues

```bash
# Classpath issues
mvn clean package
java -cp target/classes com.cleancode.exercise.[full.package.name].Main

# Check compiled classes exist
ls -la target/classes/com/cleancode/exercise/
```

## Additional Resources

- **README.md** - User-facing documentation with detailed explanations
- **Test classes** - Best examples of usage patterns
- **Main classes** - Runnable demonstrations (v3-v7)

---

**Last Updated:** 2025-11-13
**Repository:** /home/user/cleancodeExercise
**Target AI Models:** Claude, GPT-4, and similar code-aware assistants

## Summary for AI Assistants

**This repository is:**
- Educational codebase demonstrating refactoring progression
- Maven-based Java 24+ project with 7 versions
- Focused on design patterns, SOLID principles, and modern Java

**When assisting:**
- Default to v7 for new work
- Maintain version independence
- Follow functional + OO hybrid patterns
- Keep dependencies minimal
- Prioritize clarity and educational value
- Test all changes
- Respect the intentional flaws in v1-v2

**Key pattern (v7):**
```java
var registries = DecoratorRegistries.simple(System.out, emailSender);
var pipeline = Pipelines.loggingTimingEmail(
    OrderFactory.from(REGULAR),
    registries,
    LOGGING, TIMING, EMAIL_ASYNC
);
pipeline.process(customer);
```
