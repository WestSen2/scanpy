# Scanpy Single-Cell Analysis

A standalone Kimi plugin for reproducible, local single-cell RNA-seq analysis with Scanpy and AnnData. It includes the complete upstream helper toolkit, six references, four editable assets, and the skill instructions. It does not require an MCP server, credentials, or network access for local analysis.

## Requirements

- Python 3.12 or newer.
- Scanpy, reviewed against 1.12.4, and AnnData 0.10 or newer. The reviewed AnnData version is 0.13.4.
- A typical core environment can be prepared with `uv pip install "scanpy[leiden]==1.12.4"`. Choose an isolated environment and install dependencies yourself.

Optional features have separate requirements. Dask supports selected large-data operations. Loom input needs `loompy`; `seurat_v3` feature selection needs `scikit-misc`; automatic Scrublet thresholding needs `scikit-image`. Harmony and BBKNN need `harmonypy` and `bbknn` respectively. The deprecated Louvain branch needs `louvain` and may conflict with the tested Leiden stack, so use a separate environment. R, Seurat, SingleCellExperiment, and related conversion packages are optional and only needed for R-native input conversion. None of these optional integrations is installed by this plugin.

Read `skills/scanpy/SKILL.md` and its references for version-specific guidance, count provenance requirements, integration limitations, and validation checks. Cluster IDs are not cell-type assignments. Marker rankings from clusters found in the same data are exploratory, and synthetic tests do not establish biological validity.

## Install as a skill

Copy this plugin's complete `skills/scanpy/` directory, including `scripts/`, `references/`, and `assets/`, into one supported skill location:

- Kimi Code user skills: `~/.kimi-code/skills/`
- Portable user skills: `~/.agents/skills/`
- Project Kimi Code skills: `.kimi-code/skills/`
- Project portable skills: `.agents/skills/`

For example, a user-level Kimi Code installation must contain `~/.kimi-code/skills/scanpy/SKILL.md` and the adjacent resource directories. Copying only `SKILL.md` is insufficient.

Invoke the skill manually with `/skill:scanpy`, or ask for a Scanpy single-cell analysis in natural language.

## Helper paths

Examples in the skill use `${KIMI_SKILL_DIR}` for the directory containing `SKILL.md`. Resolve it from the loaded skill location and set it to that absolute directory if it is not already defined. After `cd "${KIMI_SKILL_DIR}"`, the documented `scripts/`, `references/`, and `assets/` paths work without depending on the previous working directory.

Run `python3 scripts/run_pipeline.py --help` after changing to that directory to inspect the end-to-end workflow. Each helper also has its own `--help` output.

## Licensing

The K-Dense skill content is MIT licensed, copyright 2025 K-Dense Inc. The underlying Scanpy runtime is BSD-3-Clause. Optional integrations have their own licenses. See `ATTRIBUTION.md` and the complete `LICENSE` file.
