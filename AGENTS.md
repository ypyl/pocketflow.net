# PocketFlow.NET

.NET 10 port of [Python PocketFlow](https://the-pocket.github.io/PocketFlow/).

## Build & Test

```bash
dotnet build pocketflow/pocketflow.net.sln
dotnet test pocketflow.tests/
```

## Project Structure

- `pocketflow/PocketFlow.cs` - Core library (Node, Flow, BatchNode, BatchFlow)
- `pocketflow.tests/` - MSTest unit tests
- `cookbook/` - Example usage scripts (runnable with `dotnet script`)
