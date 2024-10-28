# Introduction

This is about simple (scalar) types, aggregate types are separate.

Current practise about types is that they specify representation and ignore semantics.

Type categories:
* Numeric
* Character
* String (maybe, language design decision)
* Reference (pointer)
* Function (maybe, subset of reference?)

## Proposal

All types have at least a name (id) and a separate representation. Representation conversion is only between types of the same name.

Numeric types also have a unit spec.  Numeric types may have string representations.

Physical unit values should be obvious, including generating different types with arithmetic operations.

Index types should have index limits (no out of bounds references).

Money types have currency units.  Conversion rates are application specific, and may require accessing external systems.

There is no required hierarchy of types, a set of types may have a specified hierarchy.


