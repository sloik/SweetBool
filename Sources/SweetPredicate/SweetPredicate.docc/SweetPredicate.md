# SweetPredicate

Library for handling predicates as types.

## Overview

SweetPredicate represents predicates as first-class types that can be
combined with `and`, `or` and `not`, and mapped with `cmap`.

## Topics

### Predicate type

- ``PredicateType``
- ``PredicateType/check(_:)``
- ``PredicateType/cmap(_:)``

### Factory

- ``PredicateFactory``

### Combinators

- ``PredicateType/not``
- ``PredicateType/optionalOrFalse``
- ``PredicateType/optionalOrTrue``
- ``PredicateType/and(_:)``
- ``PredicateType/or(_:)``
