# Attribution

## Source and exact commit

This standalone Kimi plugin is a conversion of the `scanpy` skill from K-Dense Scientific Agent Skills.

- Upstream project: K-Dense Scientific Agent Skills
- Upstream author: K-Dense Inc.
- Source skill: `skills/scanpy`
- Exact source commit: `4c84072e38c381581b8217a314211d24cc20a4d3`
- Source at that commit: https://github.com/K-Dense-AI/scientific-agent-skills/tree/4c84072e38c381581b8217a314211d24cc20a4d3/skills/scanpy
- Skill-content copyright: Copyright (c) 2025 K-Dense Inc.

The read-only source snapshot supplied for this conversion does not contain Git metadata. The exact commit above is the conversion input identifier and is recorded verbatim; it could not be independently confirmed with a local `git rev-parse` operation.

## License boundaries

The K-Dense-authored skill content, including its instructions, helper scripts, references, and assets, is provided under the MIT License, copyright 2025 K-Dense Inc. The complete, unmodified K-Dense MIT license text is in this plugin's `LICENSE` file.

This skill-content license is distinct from the license of the underlying scientific runtime. Scanpy itself is licensed under BSD-3-Clause. The MIT label on this plugin does not relicense Scanpy or any other runtime dependency.

Optional integrations, including R packages, Dask, igraph, leidenalg, louvain, harmonypy, bbknn, scikit-image, scikit-misc, loompy, and rapids-singlecell, remain subject to their own licenses and distribution terms. Review the dependencies actually selected for a deployment.

## Kimi conversion modifications

- Generated a standalone Kimi `skill-only` manifest and localization structure for `scanpy`.
- Copied the complete upstream `scripts/`, `references/`, and `assets/` trees. No helper algorithm or asset payload was intentionally changed.
- Corrected the skill-content frontmatter license from `BSD-3-Clause` to `MIT` to distinguish the K-Dense skill content from the BSD-3-Clause Scanpy runtime.
- Added `${KIMI_SKILL_DIR}` path guidance and changed a repository-root helper example in `references/analysis_workflow.md` to a skill-relative invocation.
- Added this attribution, the standalone README, the full K-Dense MIT `LICENSE`, and a fully translated `locales/zh-CN.json` including prompts and skill overrides.
- Preserved optional R and clustering/integration boundaries, count and expression provenance rules, exploratory-analysis caveats, and scientific validation guidance.
- Added explicit user-approval gates before Python, R, system-package, compiler, or other dependency changes; documented installer commands are not automatic instructions.
- Excluded non-portable host restrictions and APIs, event automation, installer scripts, linked files, and machine-specific installation paths.

No registration, installation, publishing, commit, or dependency installation was performed as part of the conversion.
