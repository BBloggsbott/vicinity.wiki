# Phase 1
```
START
LLM
END
```

## Phase 2
```
START
tool_calls = NULL
DO
    IF tool_calls:
        PERFORM tool_calls
    LLM
WHILE tool_calls IS NOT EMPTY/NULL
END
```

## Phase 3
TBA