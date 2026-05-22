# DIAGRAM GENERATION PROMPT FOR AI

## Project Context: ChainTrace — Multi-Chain Transaction Trail Analyzer

You are tasked with generating 6 UML/Architecture diagrams for a blockchain forensics application called **ChainTrace**. The application traces Bitcoin and Ethereum fund flows across public blockchains.

### Project Overview

**Tech Stack:**
- Backend: Flask (Python web framework), NetworkX (graph processing)
- Frontend: D3.js (force-directed graph visualization)
- Blockchain APIs: Blockstream/Mempool (Bitcoin), Ethplorer/BlockCypher (Ethereum)
- Purpose: Multi-chain transaction trail analyzer for forensic fund flow tracing

**Core Components:**
1. **app.py** - Flask server with API routes (`/analyze`, `/tx_detail`)
2. **tracer.py** - BitcoinTracer & EthereumTracer classes for blockchain data fetching
3. **graph_builder.py** - GraphBuilder class for graph construction and pattern analysis
4. **templates/index.html** - D3.js frontend visualization
5. **static/styles.css** - Dark forensic theme styling

---

## DIAGRAM REQUIREMENTS

### 1. FUNCTIONAL MODELING (Use Case Diagram)

**Purpose:** Show user interactions with ChainTrace system

**Actors:**
- Analyst / User

**Use Cases:**
- Enter BTC/ETH address or transaction hash
- Select blockchain chain (Bitcoin or Ethereum)
- Set trace depth (1-5 hops)
- Analyze transaction trail
- View transaction graph
- Review suspicious patterns
- Inspect probable end receivers
- Fetch raw transaction details

**Relationships:**
- All use cases flow from actor
- "Analyze trail" triggers "View transaction graph", "Review patterns", "Inspect end receivers"
- System boundary should encompass all use cases

**Format:** Mermaid use case diagram with flowchart/actor notation
**Canvas Size:** 1600×1000 px
**Theme:** Dark background (#0b0f14), orange accents (#f7931a)

---

### 2. STATIC CLASS DIAGRAM

**Purpose:** Show core class relationships and methods

**Classes:**

1. **FlaskApp**
   - Methods: `index()`, `analyze()`, `tx_detail(txid)`

2. **BitcoinTracer**
   - Attributes: `session`, `_tx_cache`, `_addr_cache`
   - Methods: `detect_input_type(query)`, `fetch_transaction(txid)`, `fetch_address_txs(address)`, `fetch_address_info(address)`, `parse_transaction(tx)`, `trace_from_address(address, max_depth)`, `trace_from_transaction(txid, max_depth)`, `_trace_hops(...)`

3. **EthereumTracer**
   - Attributes: `session`, `_tx_cache`, `_addr_cache`
   - Methods: `detect_input_type(query)`, `fetch_transaction(txid)`, `fetch_address_txs(address)`, `parse_transaction(tx)`, `trace_from_address(address, max_depth)`, `trace_from_transaction(txid, max_depth)`, `_trace_hops(...)`

4. **GraphBuilder**
   - Methods: `build_graph(trace_result)`, `find_end_receivers(trace_result)`, `detect_suspicious_patterns(trace_result)`, `_explain_receiver(...)`

**Dependencies:**
- FlaskApp uses BitcoinTracer, EthereumTracer, GraphBuilder
- BitcoinTracer and EthereumTracer depend on requests library
- GraphBuilder depends on networkx library

**Format:** Mermaid classDiagram
**Canvas Size:** 1500×1100 px

---

### 3. DOMAIN MODEL DIAGRAM

**Purpose:** Show complete data model and entity relationships

**Entities:**

1. **TraceQuery**
   - Properties: `query`, `chain`, `depth`, `input_type`

2. **TraceResult**
   - Properties: `origin`, `origin_type`, `asset_symbol`, `chain`, `transactions[]`, `addresses_visited[]`, `max_depth_reached`

3. **Transaction**
   - Properties: `txid`, `block_height`, `confirmed`, `fee`, `total_in`, `total_out`

4. **Address**
   - Properties: `id`, `total_received`, `total_sent`

5. **GraphNode**
   - Properties: `id`, `node_type`, `total_received`, `total_sent`, `in_degree`, `out_degree`

6. **GraphEdge**
   - Properties: `source`, `target`, `txid`, `value`, `tx_count`

7. **PatternFlag**
   - Properties: `pattern`, `description`, `severity`, `evidence[]`

8. **EndReceiver**
   - Properties: `address`, `confidence`, `total_received`, `total_sent`, `net`, `reason`

**Relationships:**
- TraceQuery → TraceResult (produces)
- TraceResult ← Transaction (contains many)
- TraceResult ← Address (contains many)
- TraceResult ← PatternFlag (detects many)
- TraceResult ← EndReceiver (scores many)
- Transaction → GraphNode (derived from)
- Transaction → GraphEdge (derived from)

**Organize into 3 layers:**
- Input Layer: TraceQuery, TraceResult, Transaction, Address
- Graph Model Layer: GraphNode, GraphEdge, PatternFlag
- Results Layer: EndReceiver

**Format:** Mermaid classDiagram with clear relationships
**Canvas Size:** 1800×1200 px

---

### 4. ACTIVITY DIAGRAM (Process Flow)

**Purpose:** Show complete process from user submission to output

**Flow:**

1. Start: User submits query
2. Decision: Select blockchain (Bitcoin/Ethereum)
3. Decision: Detect input type (Address / TX hash / Unknown)
4. Branches:
   - If address: Trace from address
   - If TX hash: Trace from transaction
   - If unknown: Return validation error
5. Fetch and parse transactions
6. Recurse: Follow outputs up to max depth
7. Build graph structure
8. Detect suspicious patterns
9. Score probable end receivers
10. Return JSON response to UI
11. Render graph, stats, patterns, receivers
12. End

**Include decision points with clear labels and branching paths**

**Format:** Mermaid flowchart (TD - top-down)
**Canvas Size:** 1600×1100 px

---

### 5. CLASS DIAGRAM (Architecture & Interfaces)

**Purpose:** Show architectural patterns and interface implementations

**Classes/Interfaces:**

1. **AnalyzerController** (<<web controller>>)
   - Methods: `analyze()`, `tx_detail(txid)`

2. **Tracer** (<<interface>>)
   - Methods: `detect_input_type(query)`, `fetch_transaction(txid)`, `fetch_address_txs(address)`, `parse_transaction(tx)`, `trace_from_address(address, max_depth)`, `trace_from_transaction(txid, max_depth)`

3. **BitcoinTracer** (implements Tracer)
4. **EthereumTracer** (implements Tracer)
5. **GraphBuilder**
6. **TraceResult** (data model)

**Relationships:**
- AnalyzerController dispatches to Tracer (interface)
- BitcoinTracer implements Tracer
- EthereumTracer implements Tracer
- AnalyzerController uses GraphBuilder
- GraphBuilder consumes TraceResult

**Use dashed lines for implementations, solid for dependencies**

**Format:** Mermaid classDiagram with stereotypes
**Canvas Size:** 1600×1000 px

---

### 6. PACKAGE DIAGRAM (Layered Architecture)

**Purpose:** Show system layers and dependencies

**4 Layers:**

1. **Presentation Layer**
   - Components: `templates/index.html`, `static/styles.css`, D3.js UI

2. **Application Layer**
   - Components: `app.py` (Flask routes)

3. **Domain / Analysis Layer**
   - Components: `tracer.py` (BitcoinTracer, EthereumTracer), `graph_builder.py` (GraphBuilder)

4. **External Systems**
   - Bitcoin APIs: Blockstream, Mempool
   - Ethereum APIs: Ethplorer, BlockCypher
   - Libraries: networkx, requests
   - Frontend: D3.js CDN

**Dependencies:**
- Presentation → Application
- Application → Domain
- Domain → External Systems
- Presentation → D3.js (via CDN)

**Format:** Mermaid flowchart with subgraphs (TB - top-to-bottom)
**Canvas Size:** 1700×1100 px

---

## SPECIFICATIONS FOR ALL DIAGRAMS

**Format:** Mermaid diagram code (can be rendered to SVG)

**Theme/Styling:**
- Dark background: #0b0f14
- Accent color (Bitcoin): #f7931a (orange)
- Accent color (Ethereum): #6c8cff (blue)
- Text: light colors on dark background
- Clear, readable labels with proper spacing

**Quality Requirements:**
- Clear, non-overlapping elements
- Proper hierarchy and organization
- Comprehensive labels and descriptions
- Professional appearance suitable for documentation
- Optimized for GitHub README and VS Code markdown preview

**Deliverables:**
- Generate each diagram as Mermaid code block
- Provide 6 separate Mermaid code blocks (one per diagram)
- Include descriptive comments above each diagram
- Format ready for embedding in README.md

---

## EXAMPLE OUTPUT FORMAT

```mermaid
classDiagram
  class Example {
    +property1
    +method1()
  }
```

**Task:** Generate all 6 diagrams following this structure and the specifications above.
