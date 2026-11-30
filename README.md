# Velociraptor Artifacts & VQL Collection

A curated, organized collection of custom **Velociraptor** server artifacts and VQL queries for bulk client management, hunt analysis, and list comparison.

## Repository Structure

```text
velociraptor-artifacts/
├── artifacts/
│   └── server/
│       └── utils/
│           ├── Custom.Server.Utils.BulkLabel.yaml
│           ├── Custom.Server.Utils.CompareClientLists.yaml
│           └── Custom.Server.Utils.HuntFinishedClients.yaml
├── docs/
│   ├── Custom.Server.Utils.BulkLabel.docx
│   ├── Custom.Server.Utils.CompareClientLists.docx
│   ├── Custom.Server.Utils.HuntFinishedClients.docx
│   └── Velociraptor-Artifacts-Complete-Guide.docx
└── notebooks/
    └── bulk-label-examples.vql
```

## Artifacts Catalog

### Server Utilities (`artifacts/server/utils/`)

| Artifact | File | Description |
| :--- | :--- | :--- |
| **`Custom.Server.Utils.BulkLabel`** | [Custom.Server.Utils.BulkLabel.yaml](artifacts/server/utils/Custom.Server.Utils.BulkLabel.yaml) | Bulk add (`set`) or remove (`remove`) one or more labels on clients from an uploaded `.csv` or `.txt` file (supports hostnames & Client IDs, with a `DryRun` preview toggle). |
| **`Custom.Server.Utils.HuntFinishedClients`** | [Custom.Server.Utils.HuntFinishedClients.yaml](artifacts/server/utils/Custom.Server.Utils.HuntFinishedClients.yaml) | Lists all clients that finished (or match `RUNNING` / `ERROR` / `ALL`) in a specific Hunt, enriched with hostname, OS, IP, labels, and flow timestamps. |
| **`Custom.Server.Utils.CompareClientLists`** | [Custom.Server.Utils.CompareClientLists.yaml](artifacts/server/utils/Custom.Server.Utils.CompareClientLists.yaml) | Compares two uploaded `.csv` or `.txt` client lists to find entries in **List 1 only**, **List 2 only**, or **Both** (supports plain lists or named CSV columns). |

### Notebook Snippets (`notebooks/`)

| File | Description |
| :--- | :--- |
| [bulk-label-examples.vql](notebooks/bulk-label-examples.vql) | Ready-to-run Velociraptor Notebook VQL snippets for labeling clients by hostname list, Client ID list, or hostname/OS regex patterns. |

---

## How to Import into Velociraptor

1. Open the Velociraptor GUI and navigate to **View Artifacts**.
2. Click **Add an artifact** (`+`).
3. Paste the contents of any `.yaml` file from `artifacts/` and click **Save**.
4. Run server artifacts from **Server Artifacts** → **Build Server Artifact** (`+`) → select the artifact → **Configure Parameters** → **Launch**.

## Typical Workflow

1. Run **`Custom.Server.Utils.HuntFinishedClients`** on a Hunt ID and export the results to CSV.
2. Run **`Custom.Server.Utils.CompareClientLists`** to diff your target list against the finished-clients CSV (find missing endpoints).
3. Feed the resulting CSV directly into **`Custom.Server.Utils.BulkLabel`** (with `DryRun` enabled first to preview) to tag the missing or completed clients.
