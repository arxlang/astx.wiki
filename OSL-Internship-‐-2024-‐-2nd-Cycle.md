# ArxLang/ASTx

- **Documentation**: https://astx.arxlang.org
- **License**: BSD 3 Clause: https://github.com/arxlang/astx/blob/main/LICENSE
- **Code of Conduct**: https://github.com/arxlang/astx/blob/main/CODE_OF_CONDUCT.md


---

## Project Idea 1: Extending Data Type Support in ASTx

### Abstract

The ASTx project, a component of the ArxLang ecosystem, serves as an agnostic
framework for constructing and representing Abstract Syntax Trees (ASTs). Its
primary objective is to provide a versatile and language-independent structure
for ASTs, primarily catering to the needs of the ArxLang project but with the
flexibility to be utilized across various programming languages and parsing
tools. The current state of ASTx includes features like support for basic AST
blocks, control flow elements, integer data types, operators, and visibility and
scope handling for objects, along with a symbol table organized by scope.

This proposal aims to significantly extend the data type capabilities of ASTx by
introducing a broader spectrum of types. The envisioned expansion includes:

- **Integer Kinds**: Enriching the current integer type support (i8, i16, i32,
  i64) to handle a wider range of integer-based operations and representations.
- **Real Kinds**: Adding support for real number types (f32, f64), enabling ASTx
  to represent floating-point operations and values with varying precision.
- **Complex Kinds**: Integrating complex number types (c32, c64) to facilitate
  operations and representations involving complex numbers.
- **Character Types**: Implementing UTF-8 character and string support, allowing
  ASTx to handle character and string data efficiently and in a more
  standardized format.
- **Logical Kinds**: Introducing boolean (bool) data types, essential for
  representing logical operations and conditions.
- **Generic and Collection Types**: Expanding the framework to include 'Any',
  'Set', 'List', and 'Tuple' types, enhancing its ability to represent more
  complex data structures and generic type handling.

### Current State

Currently there are already some data types, such as Integer, Float, and
Boolean, but we need also to expand these datatypes to Literals and Variables,
so we can have a real implementation for each data type and create tests and
tutorials for that.

### Tasks

- https://github.com/arxlang/astx/issues/20

### Expected Outcomes

- Support for more datatypes, including it for literals and variables
- Update the documentation
- Create tutorials for the new datatypes
- Create tests for the new datatypes
- Create a blog post for the new datatypes

### Details

- Prerequisites:
  - Python
  - Object-oriented programming (OOP)
  - AST (basic knowledge)
- Expected Time: 350 hours
- Potential Mentor(s): Ivan Ogasawara

### References

- https://github.com/arxlang/astx/blob/main/src/astx/datatypes.py