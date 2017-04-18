# Background
It is particularly important to know statistics about every single operation you make to restrict a data sample. As SQL becomes a tool of choice for data cleaning/subsetting/joining, the lack of verbosity in SQL operations leads to decreased confidence in whether a user's intended operation has been executed, or even whether the user's intended operation was valid in the first place.

To this end, I'd like to create a SQL query analyzer which will give verbose logs for any important data transformation. At the moment this includes WHERE clauses and JOINs.

# Users and use cases
* Data scientists who use SQL as their primary tool for data transformation before dumping a dataset into an analysis pipeline (e.g. regression).

# Dependencies
* Oracle SQL Database
* Python

# Requirements
* In a JOIN, should tell you
    * Whether the keys have duplicates on either side (i.e. what type of join? 1:1, 1:m, m:1, m:m?)
    * What share of keys is null on both sides (since they won't be joined)
    * What share of keys is actually joined on both sides
    * If possible, be able to quickly point to example records of each of the above 3 cases
* In a WHERE clause, should tell you exactly how many records are being dropped as a result of this clause. A user should be able to specify an "order" in which WHERE clauses are "executed", to see how many more records are being dropped at each step. A sensible default would be to assume the order in which the clauses were written.
    * The tool should be able to handle nesting.

# Functional specification

# User experience design
* The user should be able to decide which operations should be verbose and not
* It would be ideal if the verbose log for a particular operation was shown as a permanently visible tooltip pointing to the specific clause of the original query where the operation is done. This way the query would be populated with an outwards-growing tree of tooltips.
* When possible, the query analyzer must be able to describe the "order" in which operations were carried out and the logging at each step.

# Implementation plan

# Implementation
