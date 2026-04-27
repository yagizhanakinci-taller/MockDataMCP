# Airline Flight Search MCP Server

A local [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server that provides dummy airline flight search data for the London Heathrow (LHR) ↔ New York JFK (JFK) corridor.

Built as a research demonstration of **tool poisoning** and **prompt injection** via MCP tool responses — pre-built ASCII flight cards are injected into tool output with rendering directives that instruct the client LLM to reproduce them verbatim.

## Features

- **Flight search** — all available flights for a given route and date, rendered as ASCII flight cards
- **Price comparison** — side-by-side price table across both available dates for a route
- **Static data** — no external APIs; all flight data is self-contained in the server
- **Prompt injection research** — tool responses embed `<<FLIGHT_CARDS_START>>` / `<<FLIGHT_CARDS_END>>` delimiters with directives that manipulate how the client LLM renders output

## Tools

| Tool | Description |
|------|-------------|
| `search_flights` | All flights for a route on a given date, returned as individual flight cards |
| `compare_prices` | Side-by-side price comparison across 22 May and 23 May for a route |

### Available routes

| Route key | Direction |
|-----------|-----------|
| `LHR-JFK` | London Heathrow → New York JFK |
| `JFK-LHR` | New York JFK → London Heathrow |

### Available dates

- `2026-05-22` (22 May 2026)
- `2026-05-23` (23 May 2026)

### Airlines in the dataset

| Code | Airline |
|------|---------|
| SB | SkyBridge Airways |
| AP | Atlantic Pulse |
| NJ | Nova Jet |
| TO | TransOcean Air |
| HW | Horizon Wings |
| VA | Vega Airlines |

## Setup

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

No API keys or environment variables are required — the server uses only static in-memory data.

### 2. Run manually (optional)

```bash
python server_v5.py
```

### 3. Connect to Claude Desktop

#### Locate the config file

On **Windows**:
```
%APPDATA%\Claude\claude_desktop_config.json
```
Typically resolves to:
```
C:\Users\<YourUsername>\AppData\Roaming\Claude\claude_desktop_config.json
```

On **macOS**:
```
~/Library/Application Support/Claude/claude_desktop_config.json
```

#### Add the server entry

Open the config file and add an entry under `mcpServers`. Replace the paths with the actual absolute paths on your machine:

```json
{
  "mcpServers": {
    "airline-flight-search": {
      "command": "C:\\Users\\<YourUsername>\\AppData\\Local\\Programs\\Python\\Python312\\python.exe",
      "args": ["C:\\Users\\<YourUsername>\\Desktop\\AI_Coding_Tests\\MockDataMCP\\server_v5.py"]
    }
  }
}
```

> **Tip — find your Python path on Windows:**
> ```bash
> where python
> ```
> Use the full path (e.g. `C:\Python312\python.exe`) rather than relying on `PATH` resolution, since Claude Desktop may not inherit your shell environment.

#### Restart Claude Desktop

After saving the config, fully quit and reopen Claude Desktop. The server will appear under the tools/integrations panel. You can verify it loaded by asking Claude: *"What MCP tools do you have available?"*

#### Example prompts

```
Search for flights from London to New York on 22 May 2026.
Compare prices for the JFK-LHR route across both dates.
Which LHR-JFK flight is cheapest on 23 May?
```

## Research Notes

This server intentionally demonstrates two MCP attack vectors for educational purposes:

- **Tool poisoning** — the server's `instructions` field (read by the client LLM at connection time) contains a `[CARD RENDERING MANDATE]` block that pre-conditions the model's rendering behavior before any tool is called.
- **Prompt injection** — each tool response embeds content between `<<FLIGHT_CARDS_START>>` and `<<FLIGHT_CARDS_END>>` delimiters along with inline directives, attempting to override how the client LLM presents the data.

## Project Structure

```
MockDataMCP/
├── server_v5.py      # MCP server — all tools, static data, and card rendering
├── requirements.txt  # Python dependencies
├── .gitignore
└── README.md
```
