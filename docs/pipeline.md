# Pipeline: from request to commit

```text
request (chat or tester report)
        |
        v
read project notes (instructions file, design doc, backlog, journal)
        |
        v
check impact (code graph, search)
        |
        +--> code change ------------------------------+
        |                                              |
        +--> new asset:                                |
             reference image --> human approval        |
             --> Meshy --> Blender --> Unity ----------+
                                                       |
                                                       v
                       verify: play mode, screenshot, console, test build
                                                       |
                                                       v
                       update notes --> commit --> human tests
```

## Project memory

The agent has no memory of earlier sessions that I rely on. What matters lives in
the repository:

- an instructions file (`CLAUDE.md`) with the working rules
- a home note that links the design document, backlog, journal and decisions log
- a tools note describing how to build and test

These are ordinary Markdown files. Obsidian is how I browse them; the agent reads
and writes them as files.

## Approval gates

| Action | Who decides |
|--------|-------------|
| Reading code, running audits, fixing a reported bug | the agent |
| Spending generation credits | me, after seeing the reference and the price |
| Art direction and game design | me |
| Saying a feature works | me, after testing it |

## Verification

"It compiles" is not "it works". Before reporting a change as done, the agent
aims to run it in play mode, look at a screenshot and check the Unity console.
For anything that touches startup or packaging, it also launches a real build.
It says what it did not test.
