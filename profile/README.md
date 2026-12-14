# The Lena Programming Language

Lena is a statically typed, compiled programming language designed around an extensible type system. It combines low-level control over data representation with high-level abstractions and interoperability with other languages.

The main idea behind Lena is to separate what a type means from how it is represented in memory. Types, their properties and their representations should be described in the language itself wherever possible, rather than hardcoded into the compiler.

## A look at Lena

```typescript
channel = type u8 {
    const DEFAULT:self = 0
}

frame~T = struct {
    private samples:T[*]
    channel:channel

    data(const self):T[] {
        self::samples
    }
}

filtered_frame~T = struct frame~T {
    quality:u8
}

event = enum {
    OK
}

robot_event = enum event {
    ANOMALY(score:f32)
}
```

Lena supports the definition of nominal types and aims to make existing type definitions, structures, enumerations and modules extensible.

## Internalization and materialization

These are two central concepts in Lena's type system:

- **Internalization** introduces a new semantic type or literal form into the language. A grammar extension and an external parser can describe how a literal is parsed into Lena's internal representation.
- **Materialization** associates a semantic type with a concrete representation for a target. An integer literal, for example, can exist independently of a particular bit width before being materialized as an `i32` or `i64`.

The idea is to allow new literal forms and types to be introduced without modifying the compiler for each one. String interpolation is one intended application of this mechanism:

```typescript
fout::out("@{frame::quality}: @{status}\n")
```

Here, the interpolated literal is intended to be processed as a structured expression within the language's type system.

## Interoperability

Lena is also designed to work with code written in other languages through external providers. For example, a program could use Julia for numerical computation and Python for data analysis:

```typescript
parallel {
    filtered = @Julia::filter(const raw)?
    status   = @Python::detect(const raw)?
}
```

Interoperability is part of the language design, not its sole purpose.

## Project status

Lena is under development. The examples above illustrate the current language design and are not a guarantee of implemented compiler functionality. The syntax and semantics may change.

[Compiler and source code](https://github.com/LenaLanguage/lena)
