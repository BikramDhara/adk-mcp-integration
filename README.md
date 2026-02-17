# Integrating Google ADK Agents with Model Context Protocol (MCP)

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![ADK](https://img.shields.io/badge/Google-ADK-green)
![MCP](https://img.shields.io/badge/Standard-MCP-orange)

## Project Overview

This project demonstrates the integration of **Google's Agent Development Kit (ADK)** with the **Model Context Protocol (MCP)**. It explores two distinct architectural patterns for building interoperable AI agents:

1.  **Agent as Client:** An ADK agent consuming tools from an external Node.js MCP Server (Google Maps).
2.  **Tool Exposure via Server:** Wrapping native ADK tools (Python) and exposing them via a custom MCP Server to be consumed by other agents.

This implementation highlights how to decouple tool logic from agent logic, allowing for modular, language-agnostic AI system design.

## Architecture

### Pattern 1: Consuming External Tools
The `maps_assistant_agent` connects to the `@modelcontextprotocol/server-google-maps` via standard input/output (stdio). It dynamically ingests tool definitions (Directions API, Places API) and executes them within the Gemini model context.

### Pattern 2: Serving Custom Tools
The `adk_server` wraps the ADK `load_web_page` function. It implements the MCP specification to list tools and handle tool execution requests. A secondary agent (`web_reader_mcp_client_agent`) connects to this local Python server to perform web scraping tasks.

## Prerequisites

* Python 3.10+
* Node.js & npm (for the Google Maps server)
* Google Cloud Project with Vertex AI API enabled
* Google Maps API Key

## Installation

1.  **Clone the repository**
    ```bash
    git clone https://github.com/BikramDhara/adk-mcp-integration
    cd adk-mcp-integration
    ```

2.  **Install Python Dependencies**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Environment Setup**
    Create a `.env` file in the root directory:
    ```ini
    GOOGLE_CLOUD_PROJECT=your-project-id
    GOOGLE_CLOUD_LOCATION=us-central1
    GOOGLE_MAPS_API_KEY=your-maps-api-key
    MODEL=gemini-2.5-flash
    ```

## Usage

### Running the Google Maps Agent
This agent uses `npx` to spin up the Maps server on demand.

1.  Run the ADK web interface:
    ```bash
    adk web google_maps_client/agent.py
    ```
2.  Open your browser to `http://localhost:8000`.
3.  Prompt: *"Give me walking directions from the Eiffel Tower to the Louvre."*

### Running the Custom MCP Server
This demonstrates an agent connecting to a local Python script acting as a server.

1.  Run the ADK web interface pointing to the client agent:
    ```bash
    adk web custom_adk_server/client_agent.py
    ```
2.  The `client_agent.py` will automatically launch `adk_server.py` as a subprocess.
3.  Prompt: *"Load the content from https://example.com and summarize it."*

## Technical Implementation Details

* **MCPToolset:** Utilized ADK's `MCPToolset` class to handle connection handshakes and tool discovery.
* **Stdio Transport:** Implemented `StdioConnectionParams` for low-latency, local process communication between agents and tool servers.
* **Tool Filtering:** Applied filters to the custom server to expose only specific capabilities (`load_web_page`) to the client agent.
