## Block Diagram

```mermaid
flowchart TD

subgraph S["Server Side"]
    SA[Server App\n Django Framework] -->|Access\nCRUD| SD[Database\n Postgres]
end

subgraph C["Client Side"]
  CA[Web Broswer] <-->|Interation| CB[Front End UI Component\nReact.js]
end
subgraph Z["LvlUp.gg "]
direction LR
S<-->|HTTP Protocol\nAPIs|C
end
```