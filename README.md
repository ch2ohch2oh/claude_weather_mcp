# Weather MCP Server

MCP server providing US weather forecasts and alerts via the National Weather Service API.

## Tools

- `get_forecast(latitude, longitude)` - Get weather forecast for coordinates
- `get_alerts(state)` - Get active weather alerts for US state (2-letter code)

## Setup

```cmd
uv run weather.py
```

## MCP Configuration

My own example config below. Make sure to restart Claude after making changes.

```json
{
  "mcpServers": {
    "weather": {
      "command": "C:\\ProgramData\\anaconda3\\Scripts\\uv.exe",
      "args": [
        "--directory",
        "C:\\Users\\Dazhi Wang\\mcp\\weather",
        "run",
        "weather.py"
      ]
    }
  }
}
```

## Demo

![Claude calling local MCP server](image.png)

The MCP server is visible in Settings > Developer

![Claude developer settings](settings.png)