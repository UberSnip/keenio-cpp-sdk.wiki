Welcome to the keenio-cpp-sdk : keentycs wiki!

The objective of this community project is to build a complete sql-like query language tailored to BigData and Analytics processing and manipulation.

Using the [KeenIO C++ SDK](https://github.com/UberSnip/keenio-cpp-sdk/wiki/KeenIO-CPP-SDK)

# Supported queries:
_`sum`, `count`, `average`_, `extraction` .

_Queries are currently `case-sensitive`._


# Syntax for KeenIO 
``<analysis_type> <collection_name>(<project_id>) <parameters, ...> <statement> <conditions>``

# Supported Analysis types
* count
* count_unique
* sum
* average

# Example query
``count pageview(<project_id>) event_collection=pageview timezone=UTC timeframe=this_100_days if keen.id>0 | path<>'//'``


***

# Setting Parameters
Setting a parameter is as simple as ``property=value`` ie: ``timezone=UTC`` would append ``&timezone=UTC`` to final querying URL.

# Exporting results
Exporting json results is achieved using the `.export` directive.

Example usage `.export=filename.json >> ...`

`.export=results.json >> count pageview(<project_id>) event_collection=pageview timezone=UTC timeframe=this_100_days if keen.id>0 | path<>'//'`

Whatever is returned will be written to "results.json".



---

Read about [filters](https://github.com/UberSnip/keenio-cpp-sdk/wiki/keentycs-Filters).
Read about [Global Variables](https://github.com/UberSnip/keenio-cpp-sdk/wiki/keentycs-Global-Variables)