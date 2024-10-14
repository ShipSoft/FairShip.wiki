General guidelines to improve the quality and readability of our C++ code. For python, see the [python guidelines](https://github.com/ShipSoft/FairShip/wiki/python-guidelines).

## General

* NEVER use `using namespace my_namespace;` in headers! Prefer `using my_namespace::my_symbol;` or prepending the namespace at the location the symbol is used.
* NEVER use C-style casts (e.g. `(TTree *)file->Get("some_tree")`;). INSTEAD, prefer `static_cast`, `dynamic_cast` (or if it's absolutely unavoidable `reinterpret_cast`), in that order.

## FairRoot/FairShip specific

* Prefer `LOG(SEVERITY)` macros to `std::cout` or the older `FairLogger->Severity(...)` methods.