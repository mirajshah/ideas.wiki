# Overview
Stata has a beautifully simple syntax and conceptual structure, however it is painfully slow to operate compared to R, Python, SQL. I'd like to allow the Stata grammar to be "backed" by any computational engine that I desire. The most salient backend is SQL, since it is so carefully tuned to make data operations extremely efficient.

# Users and use cases

# Dependencies

# Requirements
* The initial requirements would be to support a small subset of common operations in Stata (in order of ease of implementation)
    * `keep`, `drop`
    * `generate`, `replace`
    * `if` operator
    * `count`, `summarize`, `tabulate`, `ds`, `isid`
    * `merge`
    * `reshape`
    * `collapse`
    * `egen`
    * `program`
    * `preserve`, `restore`
    * Date operators, `format`
    * Time series (`xtset`) and related operators
    * Random numbers: `runiform`, `rnormal`, etc.
# Functional specification

# User experience design

# Implementation plan

# Implementation
* Investigate the creation of an abstract syntax tree for Stata. 