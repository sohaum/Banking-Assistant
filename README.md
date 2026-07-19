# Banking-Assistant-Agent

```text
# Workflow Architecture

     [ User Input ]
           │
           ▼
     [ main.py ] (CLI Interface)
           │
           ▼
  [ agent_loop.py ] ◄──────────────────────────┐
           │                                   │
           ▼                                   │
 [ gemini_client.py ]                          │ (Loop until
           │                                   │  Final Answer)
           ▼                                   │
     [ Gemini API ]                            │
           │                                   │
           ▼                                   │
   [ Tool Decision? ]                          │
    /              \                           │
  YES               NO                         │
  /                  \                         │
 ▼                    ▼                        │
[ tools/ ]     [ Final Answer ]                │
 │                    │                        │
 ▼                    └────────────────────────┤
[ mock_db.py ]                                 │
 │                                             │
 ▼                                             │
[ Tool Result ] ───────────────────────────────┘
 │
 ▼
[ CLI Displays Response ]
```
