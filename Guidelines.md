How to do things right
======================

Assumptions
-----------
For the sake of this document let's assume that the nail's _name_ is **Example**.

Namespace
---------
- prefix all your functions with a capitalized _name_
- prefix all your global variables with two underscores and upcased _name_
- avoid defining a function named _name_
```bash
declare -gr __EXAMPLE_VERSION='0.0.0-dev'
function Example.print_version {
    echo "${__EXAMPLE_VERSION}"
}
function Example {
    : 'functions like this are discouraged'
}
```
