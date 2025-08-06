# MCP Python Server

This project is a simple MCP (Model Context Protocol) server written in Python. It provides several tools:

- `say_hello`: Greets a user by name.
- `list_directory`: Lists the contents of a directory.
- `list_details`: Lists the contents of a directory with details (name, size, type, last modified).
- `get_weather`: Fetches the current weather for a given city or country using wttr.in.

## Requirements
- Python 3.7+
- `requests` library
- MCP server libraries (see your environment setup)

## Usage
Run the server:
```bash
python my_mcp_server.py
```

## Example
```
> say_hello("Alice")
Hello, Alice! Welcome to MCP.

> get_weather("Sydney")
Sydney: ⛅️  +16°C
```

## Author
[edlyana](https://github.com/edlyana)
