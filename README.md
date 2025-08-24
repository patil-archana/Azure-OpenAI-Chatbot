# Azure OpenAI Chatbot (.NET 8 MVC)

Minimal chat UI that calls **Azure OpenAI Chat Completions**.
Configure your **AZURE_OPENAI_ENDPOINT**, **AZURE_OPENAI_KEY**, and **AZURE_OPENAI_DEPLOYMENT**.

## Quick Start
1) Create an Azure OpenAI resource and a GPT-4o or GPT-4 deployment.
2) Set values in `src/Chatbot.Web/appsettings.json`.
3) Run:
   ```bash
   cd src/Chatbot.Web
   dotnet restore
   dotnet run
   ```

## Architecture
See `diagram.md`.
