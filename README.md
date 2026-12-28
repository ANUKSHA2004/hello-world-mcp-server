<div align="center">

# Hello World of MCP Servers

### Building MCP Server and Client Applications with FastMCP

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastMCP](https://img.shields.io/badge/FastMCP-009688?style=for-the-badge)
![MCP](https://img.shields.io/badge/MCP-121212?style=for-the-badge)
![AsyncIO](https://img.shields.io/badge/AsyncIO-2563EB?style=for-the-badge)

</div>

## Overview

This project introduces the fundamentals of the Model Context Protocol (MCP) through a simple server and client implementation using FastMCP.

FastMCP simplifies interaction with the official MCP SDK, enabling developers to expose Python functions as tools and invoke them through a standardized communication protocol.

This project establishes the foundation for developing AI agents and integrating external tools with large language models.

## Objectives

- Understand MCP client-server architecture.
- Build a custom MCP server using FastMCP.
- Implement an asynchronous MCP client.
- Register and discover tools.
- Execute remote functions through MCP.
- Understand request and response handling.

## System Architecture

```mermaid
flowchart TD
    A["User Application"] <--> B["MCP Client"]

    subgraph Client["Client Layer"]
        B <--> C["Async Request Handler"]
    end

    subgraph Communication["Communication Layer"]
        D["MCP Transport"]
        E["JSON-RPC Messages"]
        D <--> E
    end

    subgraph Server["Server Layer"]
        F["FastMCP Server"]
        G["Tool Registry"]
        H["Python Functions"]
        F <--> G
        G <--> H
    end

    C <--> D
    E <--> F

    style A fill:#0f172a,color:#fff
    style B fill:#2563eb,color:#fff
    style C fill:#2563eb,color:#fff
    style D fill:#7c3aed,color:#fff
    style E fill:#7c3aed,color:#fff
    style F fill:#059669,color:#fff
    style G fill:#059669,color:#fff
    style H fill:#ea580c,color:#fff
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application development |
| FastMCP | MCP server and client development |
| MCP SDK | Protocol implementation |
| AsyncIO | Asynchronous communication |
| JSON-RPC | Structured message exchange |

## Application Workflow

```mermaid
flowchart TD
    A([Start]) --> B[Initialize MCP Server]
    B --> C[Register Tools]
    C --> D[Initialize MCP Client]
    D --> E[Establish Connection]
    E --> F[Discover Tools]
    F --> G[Invoke Tool]
    G --> H[Execute Python Function]
    H --> I[Return Result]
    I --> J[Display Output]
    J --> K[Close Connection]
    K --> L([End])

    style A fill:#059669,color:#fff
    style F fill:#2563eb,color:#fff
    style G fill:#7c3aed,color:#fff
    style H fill:#0891b2,color:#fff
    style L fill:#dc2626,color:#fff
```

## Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant C as MCP Client
    participant S as FastMCP Server
    participant T as Python Tool

    U->>C: Start application
    C->>S: Initialize connection
    S-->>C: Server capabilities
    C->>S: List available tools
    S-->>C: Tool definitions
    C->>S: Call selected tool
    S->>T: Execute function
    T-->>S: Execution result
    S-->>C: Structured response
    C-->>U: Display output
```

## Project Structure

```text
hello-world-mcp-server/
├── server.py
├── client.py
├── requirements.txt
├── .gitignore
└── README.md
```

## Installation

### Create Virtual Environment

```bash
python -m venv .venv
```

### Activate Virtual Environment

```bash
source .venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

## Illustrative Example

### Input

```text
Name: Anuksha
```

### Expected Response

```text
Hello, Anuksha!
```

This example illustrates how a greeting tool could process a client request.

## Learning Outcomes

- MCP architecture fundamentals
- Custom tool development
- Client-server communication
- Asynchronous Python programming
- Tool discovery and invocation
- AI application integration

## Future Enhancements

- [ ] Multiple custom tools
- [ ] HTTP transport support
- [ ] LLM integration
- [ ] Resource and prompt management
- [ ] Authentication
- [ ] Docker deployment
- [ ] Interactive web interface

## References

- [Model Context Protocol](https://modelcontextprotocol.io/)
- [FastMCP](https://gofastmcp.com/)
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk)

## Acknowledgements

Developed as part of the Skills Network learning lab on MCP server development.

---

## Author

**Anuksha K**

M.Tech – Data Science
