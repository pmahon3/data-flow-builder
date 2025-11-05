# Data Flow Builder

An interactive, visual tool for creating and modeling data flows in distributed systems. Build your flow diagrams with a simple form interface, then export to CSV or JSON.

**Single-file HTML tool** — no backend, no dependencies, no installation required. Just open in any modern browser.

---

## Features

- **Visual Flow Builder** — Create nodes and connections with forms (no CSV editing required)
- **Interactive Diagram** — Drag-and-drop nodes to arrange your architecture
- **Real-time Updates** — See your flow diagram update as you add nodes and connections
- **Export Options** — Save as CSV (for analysis tools) or JSON (for backup/sharing)
- **Storage Modeling** — Track capacity, usage, replication factors, and write amplification
- **No Setup** — Pure client-side HTML/JS, works offline

---

## How to Use

### 1. Open the Tool

```bash
open flow_builder.html
```

The tool loads with sample data to help you get started.

### 2. Add Nodes

Use the **"1. Add Nodes"** section in the sidebar:

- **Node Name**: e.g., "Warehouse", "Analytics", "Landing"
- **Type**:
  - `storage` — Has capacity limits (databases, data lakes, etc.)
  - `service` — No storage constraints (APIs, processing services, etc.)
- **Capacity (GB)**: Optional, for storage nodes
- **Used (GB)**: Current storage usage

Nodes appear in the diagram and can be dragged to arrange them visually.

### 3. Add Flows

Use the **"2. Add Flows"** section:

- **Source Node**: Where data originates
- **Target Node**: Where data moves to
- **Data Volume (GB)**: Amount of data transferred
- **Flow Tag**: Optional label (e.g., "etl", "backup", "delete")
- **Replication Factor**: Storage copies (default: 1)
- **Write Amplification**: Storage overhead multiplier (default: 1)

Flows appear as arrows in the diagram with thickness proportional to data volume.

### 4. Export Your Work

- **Export CSV**: Downloads `flows.csv` and `nodes_storage.csv` for use in analytics or capacity planning tools
- **Export JSON**: Downloads a single `data_flows.json` file containing all nodes and flows
- **Import JSON**: Load a previously saved JSON file to continue editing

---

## Use Cases

### Storage Capacity Planning
Model data flows into storage systems with replication and write amplification to understand true storage requirements.

### Data Pipeline Design
Visualize ETL pipelines, data movement between services, and identify bottlenecks.

### System Architecture Documentation
Create visual documentation of how data flows through your distributed systems.

### What-If Analysis
Quickly model different scenarios by adjusting volumes, adding nodes, or changing flows.

---

## Exported CSV Formats

### `flows.csv`

| Column | Description |
|--------|-------------|
| `flow_tag` | Optional label (e.g., etl, backup, delete) |
| `source` | Source node name |
| `target` | Target node name |
| `period_start` | ISO 8601 timestamp (defaults to current time) |
| `period_end` | ISO 8601 timestamp (defaults to +1 hour) |
| `units` | Always "GB" |
| `gb_requested` | Data volume in gigabytes |
| `replication_factor` | Number of copies (default: 1) |
| `write_amplification` | Storage overhead multiplier (default: 1) |

### `nodes_storage.csv`

| Column | Description |
|--------|-------------|
| `node` | Node name |
| `type` | "storage" or "service" |
| `capacity_gb` | Total capacity (empty for services) |
| `base_used_gb` | Current usage |
| `base_timestamp` | ISO 8601 timestamp of measurement |

---

## Exported JSON Format

```json
{
  "nodes": [
    {
      "id": "1",
      "name": "Warehouse",
      "type": "storage",
      "capacity_gb": 150000,
      "base_used_gb": 60000,
      "x": 500,
      "y": 300
    }
  ],
  "flows": [
    {
      "id": "10",
      "sourceId": "1",
      "targetId": "2",
      "source": "Landing",
      "target": "Warehouse",
      "gb_requested": 200,
      "flow_tag": "etl",
      "replication_factor": 3,
      "write_amplification": 1.1
    }
  ],
  "exported": "2025-11-04T12:00:00.000Z"
}
```

The JSON format preserves node positions and IDs, making it perfect for saving and loading your work.

---

## Tips

- **Drag nodes** in the diagram to arrange them how you want
- **Press Enter** after typing a node name or flow volume to quickly add it
- **Load Sample** to see an example configuration
- **Link thickness** scales with data volume (thicker = more GB)
- **Color coding**: Green nodes = storage, Blue nodes = services
- Use **flow_tag="delete"** to model data deletion/cleanup operations

---

## Technical Details

- **Pure client-side** — No server required, all processing in-browser
- **D3.js** for interactive diagram rendering
- **Local storage** — Nothing is sent to any server
- **Works offline** — Download once, use anywhere
- **Browser support** — Modern browsers (Chrome, Firefox, Safari, Edge)

---

## Example Workflow

1. Add nodes: "Landing", "Warehouse", "Analytics"
2. Add flow: Landing → Warehouse (200 GB, tag: "etl")
3. Add flow: Warehouse → Analytics (50 GB, tag: "query")
4. Drag nodes to arrange them left-to-right
5. Export CSV for capacity planning analysis
6. Export JSON to save your work

---

## Questions?

This is a simple visual tool for modeling data flows. For advanced features like time-series analysis, filtering, or storage headroom calculations, you can:

1. Export the CSV files
2. Import them into analysis tools like Python (pandas), Excel, or BI platforms
3. Build custom visualizations or reports

The goal of this tool is to make it **easy to create** the data model, not to replace specialized analysis software.
