# CVaaS Custom Dashboards

A collection of custom dashboards for [Arista CloudVision as a Service (CVaaS)](https://www.arista.com/en/products/eos/eos-cloudvision), built using the CVaaS Dashboard framework with AQL queries and built-in metric widgets.

Feel free to use, modify, and contribute.

---

## Requirements

- Access to a CVaaS instance
- Permissions to manage custom dashboards (Studio / Dashboards section)
- CVaaS CLI tool (`cvprac` or the native `cv` CLI) **or** manual import via the CVaaS UI

---

## How to install a dashboard

### Option A — CVaaS UI (manual)

1. In CVaaS, navigate to **Dashboards → Custom Dashboards**.
2. Click **Import** and upload the dashboard `config.yaml` from the relevant `src/` subfolder.

### Option B — CLI (automated)

```bash
# Example using the cv CLI
cv dashboard import --file src/<dashboard-folder>/<dashboard-uuid>/config.yaml
```

Replace `<dashboard-folder>` and `<dashboard-uuid>` with the actual directory names from this repo.

---

## Dashboards

### 1. Transceiver Dashboard

**Folder:** `src/transceiver-dashboard-01-bmajda/`  
**Version:** 0.0.1

A two-widget dashboard that gives you a quick inventory view of all optical transceivers and DAC/AOC cables across your network.

#### Widgets

| Widget | Type | Description |
|---|---|---|
| Transceiver Table | AQL table | Lists every unique Part Number / Vendor combination with an aggregated quantity across all devices |
| Transceiver Graph | Donut chart | Breaks down interfaces by transceiver type (`INTERFACE_XCVR_TYPE` metric) |

#### How it works

The table widget runs an AQL query that iterates over `/Sysdb/hardware/archer/xcvr/status/all/*` on every device, extracts `vendorPn` and `vendorName` from the `vendorInfo` struct, and groups duplicates by counting them. The graph widget uses the built-in `INTERFACE_XCVR_TYPE` metric filtered to `status:active` interfaces.

#### Screenshot

![Transceiver Dashboard](screenshots/transceiver-dashboard-01.png)

---

## Repository structure

```
src/
└── <dashboard-name>/          # One folder per dashboard package
    ├── config.yaml            # Package metadata (name, version, description)
    └── <dashboard-uuid>/
        ├── config.yaml        # Dashboard layout and widget definitions
        └── *.aql              # AQL query files referenced by widgets
screenshots/
└── <dashboard-name>.png       # Preview screenshots
```

---

## Contributing

Contributions are welcome. To add a new dashboard:

1. Fork this repository.
2. Export your dashboard from CVaaS and place it under `src/<your-dashboard-name>/`.
3. Add a screenshot to `screenshots/`.
4. Add an entry to the **Dashboards** section in this README following the existing format.
5. Open a pull request.

---

## License

[MIT](LICENSE)
