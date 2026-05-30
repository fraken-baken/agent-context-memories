# Agents Context Memories - Development Plan

## Project Overview

**Goal:** Build an MCP (Model Context Protocol) server for saving and restoring development project context across sessions.

**Architecture:**
- **Type:** MCP stdio server
- **Language:** Python 3.12.3
- **Database:** SQLite (Phase 1) → Qdrant (Phase 2)
- **Web Interface:** Streamlit-based UI

---

## Phase 1: MVP with SQLite

### Goals
1. Basic MCP server with stdio transport
2. Two core tools: `save_context` and `restore_context`
3. SQLite database for persistence
4. Simple web interface for manual testing
5. Educational focus on Python + MCP fundamentals

---

## Project Structure

```
agent-context-memories/
├── src/
│   ├── __init__.py
│   ├── mcp_server/
│   │   ├── __init__.py
│   │   ├── server.py           # MCP server entry point
│   │   ├── tools.py            # Tool implementations
│   │   └── config.py           # Configuration management
│   ├── storage/
│   │   ├── __init__.py
│   │   ├── base.py             # Abstract storage interface
│   │   ├── sqlite_storage.py   # SQLite implementation
│   │   └── models.py           # SQLAlchemy models
│   └── web/
│       ├── __init__.py
│       └── app.py              # Streamlit web interface
├── tests/
│   ├── __init__.py
│   ├── test_mcp_server.py
│   └── test_storage.py
├── docs/
│   ├── getting-started.md
│   ├── api-reference.md
│   └── architecture.md
├── requirements.txt
├── pyproject.toml
├── README.md
└── .env.example
```

---

## Step-by-Step Implementation Plan

### Step 1: Project Setup

**Tasks:**
- Create directory structure
- Initialize Python project with `pyproject.toml`
- Create virtual environment
- Install dependencies

**Dependencies:**
```toml
# pyproject.toml
[project]
name = "agent-context-memories"
version = "0.1.0"
description = "MCP server for project context persistence"
requires-python = ">=3.12"
dependencies = [
    "fastmcp>=2.0.0",
    "sqlalchemy>=2.0.0",
    "aiosqlite>=0.19.0",
    "streamlit>=1.28.0",
    "pydantic>=2.0.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=7.0.0",
    "pytest-asyncio>=0.21.0",
    "ruff>=0.1.0",
    "mypy>=1.0.0",
]

[tool.uv]
dev-dependencies = [
    "pytest>=7.0.0",
    "pytest-asyncio>=0.21.0",
    "ruff>=0.1.0",
    "mypy>=1.0.0",
]
```

**Package Manager:** Using `uv` for modern, fast dependency management and virtual environment creation.

**Checklist:**
- [ ] Create directory structure (including `data/` directory)
- [ ] Create `pyproject.toml` with uv configuration
- [ ] Set up virtual environment using `uv venv`
- [ ] Install dependencies using `uv pip install`

---

### Step 2: Database Layer (SQLite)

**Concepts to learn:**
- SQLAlchemy ORM basics
- Async database operations
- Database migrations (optional for Phase 1)

**Implementation:**

```python
# src/storage/models.py
from sqlalchemy import Column, String, Text, DateTime, Integer
from sqlalchemy.ext.declarative import declarative_base
from datetime import datetime

Base = declarative_base()

class ContextRecord(Base):
    __tablename__ = "context_records"
    
    id = Column(Integer, primary_key=True)
    project_id = Column(String(255), nullable=False, index=True)
    context_json = Column(Text, nullable=False)
    created_at = Column(DateTime, default=datetime.utcnow)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
```

```python
# src/storage/sqlite_storage.py
from typing import Optional
from sqlalchemy.ext.asyncio import AsyncSession, create_async_engine
from sqlalchemy.orm import sessionmaker
from .models import Base, ContextRecord

class SQLiteStorage:
    def __init__(self, db_path: str = "data/context_db.sqlite"):
        self.engine = create_async_engine(f"sqlite+aiosqlite:///{db_path}")
        self.SessionLocal = sessionmaker(
            self.engine, class_=AsyncSession, expire_on_commit=False
        )
    
    async def initialize(self):
        async with self.engine.begin() as conn:
            await conn.run_sync(Base.metadata.create_all)
    
    async def save_context(self, project_id: str, context_json: str) -> int:
        async with self.SessionLocal() as session:
            record = ContextRecord(
                project_id=project_id,
                context_json=context_json
            )
            session.add(record)
            await session.commit()
            await session.refresh(record)
            return record.id
    
    async def restore_context(self, project_id: str) -> Optional[str]:
        async with self.SessionLocal() as session:
            result = await session.execute(
                session.get(ContextRecord, project_id)
            )
            record = result.scalar_one_or_none()
            return record.context_json if record else None
```

**Checklist:**
- [ ] Create SQLAlchemy models
- [ ] Implement SQLite storage class
- [ ] Add async database operations
- [ ] Create database initialization logic

---

### Step 3: MCP Server Implementation

**Concepts to learn:**
- Model Context Protocol (MCP) basics
- MCP stdio transport
- Tool definitions and handlers
- Request/response patterns

**Implementation:**

```python
# src/mcp_server/server.py
from fastmcp import FastMCP
from src.storage.sqlite_storage import SQLiteStorage

# Initialize FastMCP server
mcp = FastMCP("agent-context-memories")

# Initialize storage
storage = SQLiteStorage()

@mcp.tool()
async def save_context(project_id: str, context_json: str) -> str:
    """Save project context to persistent storage.
    
    Args:
        project_id: Unique project identifier
        context_json: JSON string containing context data
        
    Returns:
        Confirmation message with record ID
    """
    record_id = await storage.save_context(project_id, context_json)
    return f"Context saved with ID: {record_id}"

@mcp.tool()
async def restore_context(project_id: str) -> str:
    """Restore project context from persistent storage.
    
    Args:
        project_id: Unique project identifier
        
    Returns:
        Context JSON string or error message
    """
    context_json = await storage.restore_context(project_id)
    if context_json:
        return context_json
    else:
        return f"No context found for project: {project_id}"

if __name__ == "__main__":
    import asyncio
    
    async def main():
        await storage.initialize()
        mcp.run()
    
    asyncio.run(main())
```

**Note:** Using `FastMCP` library which provides a simpler, decorator-based API compared to the low-level MCP server API.

**Checklist:**
- [ ] Create MCP server class
- [ ] Implement `list_tools` handler
- [ ] Implement `call_tool` handler
- [ ] Add `save_context` tool logic
- [ ] Add `restore_context` tool logic
- [ ] Configure stdio transport

---

### Step 4: Configuration Management

**Implementation:**

```python
# src/mcp_server/config.py
from pydantic import BaseModel
from typing import Optional
import os

class Settings(BaseModel):
    database_path: str = os.getenv("DATABASE_PATH", "context_db.sqlite")
    log_level: str = os.getenv("LOG_LEVEL", "INFO")
    
    class Config:
        env_file = ".env"

settings = Settings()
```

**Checklist:**
- [ ] Create settings model with Pydantic
- [ ] Add environment variable support
- [ ] Create `.env.example` file

---

### Step 5: Web Interface (Streamlit)

**Concepts to learn:**
- Streamlit basics
- Interactive UI components
- JSON editing and validation

**Implementation:**

```python
# src/web/app.py
import streamlit as st
import json
import asyncio
from src.storage.sqlite_storage import SQLiteStorage

st.set_page_config(page_title="Context Memory", layout="wide")

st.title("Agent Context Memories")

# Initialize storage
if "storage" not in st.session_state:
    st.session_state.storage = SQLiteStorage()
    asyncio.run(st.session_state.storage.initialize())

# Tabs for different operations
tab1, tab2, tab3 = st.tabs(["Save Context", "Restore Context", "List Projects"])

with tab1:
    st.header("Save Project Context")
    project_id = st.text_input("Project ID", placeholder="my-project-123")
    context_json = st.text_area(
        "Context JSON",
        height=300,
        placeholder='{"prompt": "...", "files": [...], "state": {...}}'
    )
    
    if st.button("Save Context"):
        if project_id and context_json:
            try:
                # Validate JSON
                json.loads(context_json)
                record_id = asyncio.run(
                    st.session_state.storage.save_context(project_id, context_json)
                )
                st.success(f"Context saved successfully! Record ID: {record_id}")
            except json.JSONDecodeError as e:
                st.error(f"Invalid JSON: {e}")
        else:
            st.warning("Please fill in both fields")

with tab2:
    st.header("Restore Project Context")
    project_id = st.text_input("Project ID", placeholder="my-project-123")
    
    if st.button("Restore Context"):
        if project_id:
            context_json = asyncio.run(
                st.session_state.storage.restore_context(project_id)
            )
            if context_json:
                st.code(context_json, language="json")
            else:
                st.warning(f"No context found for project: {project_id}")
        else:
            st.warning("Please enter a Project ID")

with tab3:
    st.header("Saved Projects")
    # Add a method to list all projects in storage
    st.info("Project listing will be implemented in future iterations")
```

**Checklist:**
- [ ] Create Streamlit app structure
- [ ] Implement Save Context tab
- [ ] Implement Restore Context tab
- [ ] Add JSON validation
- [ ] Style with Streamlit components

---

### Step 6: Testing

**Implementation:**

```python
# tests/test_storage.py
import pytest
from src.storage.sqlite_storage import SQLiteStorage

@pytest.fixture
async def storage():
    s = SQLiteStorage(db_path="test_db.sqlite")
    await s.initialize()
    yield s
    # Cleanup
    import os
    os.remove("test_db.sqlite")

@pytest.mark.asyncio
async def test_save_and_restore_context(storage):
    project_id = "test-project"
    context = '{"key": "value"}'
    
    record_id = await storage.save_context(project_id, context)
    assert record_id > 0
    
    restored = await storage.restore_context(project_id)
    assert restored == context
```

**Checklist:**
- [ ] Create test for storage layer
- [ ] Create test for MCP tools
- [ ] Run pytest to verify tests pass

---

### Step 7: Documentation

**Files to create:**

1. **README.md** - Main project documentation
2. **docs/getting-started.md** - Setup and installation guide
3. **docs/api-reference.md** - Tool API documentation
4. **docs/architecture.md** - System architecture overview

**Checklist:**
- [ ] Update README.md with project overview
- [ ] Create getting-started guide
- [ ] Create API reference
- [ ] Create architecture documentation

---

### Step 8: Integration with MCP Clients

**Configuration examples:**

**For VS Code / Kilo:**
```json
{
  "mcpServers": {
    "agent-context-memories": {
      "command": "uv",
      "args": ["run", "-m", "src.mcp_server.server"],
      "cwd": "/path/to/agent-context-memories"
    }
  }
}
```

**Alternative (with virtual environment activated):**
```json
{
  "mcpServers": {
    "agent-context-memories": {
      "command": "python",
      "args": ["-m", "src.mcp_server.server"],
      "cwd": "/path/to/agent-context-memories"
    }
  }
}
```

**Checklist:**
- [ ] Create MCP client configuration examples
- [ ] Test with Kilo/VS Code MCP client
- [ ] Document integration steps

---

## Learning Objectives

### Python Fundamentals
- Async/await patterns with `asyncio`
- SQLAlchemy ORM and async sessions
- Pydantic for data validation
- Package structure and imports

### MCP Protocol
- MCP server architecture
- Tool definitions and schemas
- stdio transport layer
- Request/response handling

### Database Design
- SQLite basics
- SQLAlchemy models
- Async database operations
- Data persistence patterns

### Web Development
- Streamlit for rapid prototyping
- State management in web apps
- JSON handling in UI

---

## Future Enhancements (Phase 2)

1. **Qdrant Integration**
   - Vector embeddings for semantic search
   - Similarity-based context retrieval
   - Hybrid SQL + vector queries

2. **Extended Tool Set**
   - `list_contexts(project_id)` - List all saved contexts
   - `delete_context(project_id, context_id)` - Delete specific context
   - `search_contexts(project_id, query)` - Semantic search

3. **Advanced Features**
   - Context versioning
   - Context diffing
   - Automatic context capture hooks
   - Multi-user support

4. **Web Interface Enhancements**
   - Context history timeline
   - Context comparison view
   - Export/import functionality

---

## Success Criteria

- [x] MCP server starts and responds to initialization
- [x] `save_context` tool stores data in SQLite
- [x] `restore_context` tool retrieves data from SQLite
- [x] Web interface allows manual testing
- [x] Tests pass for core functionality
- [x] Documentation covers setup and usage

---

## Timeline Estimate

| Step | Description | Estimated Time |
|------|-------------|----------------|
| 1 | Project Setup | 30 min |
| 2 | Database Layer | 1 hour |
| 3 | MCP Server | 2 hours |
| 4 | Configuration | 30 min |
| 5 | Web Interface | 1.5 hours |
| 6 | Testing | 1 hour |
| 7 | Documentation | 1 hour |
| 8 | Integration | 1 hour |
| **Total** | | **~8 hours** |

---

## Notes for Educational Purpose

This plan is designed to teach:
1. **Python async programming** - All database and MCP operations use async/await
2. **MCP protocol** - Hands-on experience with the Model Context Protocol
3. **Database design** - From simple SQLite to future Qdrant integration
4. **Full-stack development** - Backend server + web UI
5. **Testing practices** - Unit tests for core functionality
6. **Documentation** - Keeping docs in sync with code

Each step builds on the previous one, allowing you to understand the complete flow from database to MCP client.