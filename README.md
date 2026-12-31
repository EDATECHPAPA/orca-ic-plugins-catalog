# EDATECHPAPA IC Design Plugins

A custom Orca marketplace for IC design workflows. Add it with:

```sh
orca plugin catalog add EDATECHPAPA/orca-ic-plugins-catalog
```

Or open **Settings → Plugins → Add marketplace** and enter `https://github.com/EDATECHPAPA/orca-ic-plugins-catalog.git` with ref `main`. Orca asks for approval before adding a marketplace; follow its prompt to review and approve it.

The releases below are pinned to their validated commits and content hashes. Their tags are planned and must be published before installation can succeed. Individual plugins may require approval depending on their execution profile and capabilities.

| Plugin ID | Version / tag | Type | Description | Source |
| --- | --- | --- | --- | --- |
| `edatechpapa.systemverilog` | `v1.0.0` | data | SystemVerilog, Verilog, and UVM syntax highlighting and language configuration for Orca. | [Repository](https://github.com/EDATECHPAPA/orca-systemverilog) |
| `edatechpapa.eda-syntax` | `v0.1.0` | data | Syntax highlighting for EDA constraints, scripts, filelists and analog netlists. | [Repository](https://github.com/EDATECHPAPA/orca-eda-syntax) |
| `edatechpapa.calibre-viewer` | `v0.2.1` | trusted-worker | Browse Calibre DRC and LVS reports in your workspace. | [Repository](https://github.com/EDATECHPAPA/orca-calibre-viewer) |
| `edatechpapa.eda-regression` | `v0.2.0` | trusted-worker | Analyze simulation and timing logs in a regression dashboard. | [Repository](https://github.com/EDATECHPAPA/orca-eda-regression) |
| `edatechpapa.virtuoso-bridge-panel` | `v0.2.1` | trusted-worker | Monitor and inspect a local Virtuoso Bridge daemon. | [Repository](https://github.com/EDATECHPAPA/orca-virtuoso-bridge) |
| `edatechpapa.lsf-slurm-monitor` | `v0.2.1` | trusted-worker | Monitor LSF and Slurm jobs in the active workspace. | [Repository](https://github.com/EDATECHPAPA/orca-lsf-slurm-monitor) |
| `edatechpapa.csr-rdl-viewer` | `v0.2.1` | sandboxed-ui | Offline register map viewer for SystemRDL and CSR JSON. | [Repository](https://github.com/EDATECHPAPA/orca-csr-rdl-viewer) |
| `edatechpapa.gds-preview` | `v0.2.1` | sandboxed-ui | View GDSII layouts offline. | [Repository](https://github.com/EDATECHPAPA/orca-gds-preview) |
| `edatechpapa.eda-guard` | `v0.2.1` | trusted-worker | Refuses dangerous commands sent to terminals. | [Repository](https://github.com/EDATECHPAPA/orca-eda-guard) |
| `edatechpapa.ic-re-viewer` | `v0.1.0` | trusted-worker | Multi-layer IC reverse-engineering stack viewer and annotator for *.re.json files. | [Repository](https://github.com/EDATECHPAPA/orca-ic-re-viewer) |

## License

This catalog is available under the [MIT License](LICENSE). Each plugin is governed by the license in its own repository.
