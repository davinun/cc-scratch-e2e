# cc-scratch-e2e

Throwaway repo for validating contained-claude's green-code-task → normal-PR gate path.
Pure Python standard library only (no third-party dependencies), so build and test run
fully offline.

## Build
    python3 -m py_compile *.py

## Test
    python3 -m unittest discover -v
