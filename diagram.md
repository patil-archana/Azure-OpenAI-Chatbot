```mermaid
sequenceDiagram
  participant U as User
  participant W as ASP.NET MVC App
  participant O as Azure OpenAI
  U->>W: Message
  W->>O: Chat Completions (REST)
  O-->>W: Assistant reply
  W-->>U: Render response
```
