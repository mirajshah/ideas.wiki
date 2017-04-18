# Overview
Stata supports the general purpose [odbc](http://www.stata.com/manuals13/dodbc.pdf), but data transfer is painfully slow ([Stata Corp is aware of this](http://www.stata.com/support/faqs/data-management/using-plugin-to-connect-to-database/)). For the R programming language, Oracle implemented [ROracle](https://cran.r-project.org/web/packages/ROracle/index.html), which is several times faster than [RODBC](https://cran.r-project.org/web/packages/RODBC/index.html), simply by putting operations through the Oracle Call Interface (OCI) ([benchmarks](https://blogs.oracle.com/R/entry/r_to_oracle_database_connectivity)). Similarly for Python, [cx_Oracle](https://cx-oracle.readthedocs.io/en/latest/) is marginally faster than [pyodbc](https://github.com/mkleehammer/pyodbc/wiki).

I'd like to implement a Stata package which uses the OCI to pull data from Oracle.

# Users and use cases

# Dependencies
* Oracle SQL database

# Requirements
* Should conform to the same interface as Stata's `odbc` package.

# Functional specification

# User experience design

# Implementation plan
* Investigate the Stata C API, [stplugin.h](http://www.stata.com/plugins/stplugin.c).
    * Use [stata-pydata](https://github.com/thomas9t/stata-pydata) as a reference

# Implementation