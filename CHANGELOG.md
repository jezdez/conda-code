# Changelog

## Unreleased

## 0.10.1

- Package the extension with vsce 4.1
- Update development dependencies, including ESLint 10, and apply npm security
  fixes to build and test tooling. The published extension's runtime
  dependencies are unchanged

## 0.10.0

- Leave out workspace creation, and fail Quick Create without a project input,
  when the project `.conda` is already a conda environment. The workspace's
  default `.conda/envs` directory would be inside that environment
- Refuse to remove a prefix whose `envs` directory contains other conda
  environments, such as workspace environments below a project `.conda` prefix,
  because conda would delete them with it

## 0.9.0

- Use the public Python Environments 1.4 API for package metadata watch targets,
  workspace direct dependency names, and package-manager version reporting
- Look up regular package versions through the owning conda installation and
  generate exact-version install specifications
- Reject invalidated package reads, recheck ownership and routing before each
  mutation, and refresh package data after partial failures
- Confirm additions to shared features with legacy workspace metadata and skip
  the entire mutation batch in headless mode when confirmation is required
- Report unit-test coverage and extend the isolated VS Code smoke test to cover
  terminal activation, debug interpreter selection, and package watcher events

## 0.8.0

- Honor headless package requests without showing prompts or changing shared
  workspace declarations that require confirmation
- Create workspace environment declarations with selected features and import
  `environment.yml` declarations through command-palette actions backed by
  conda-workspaces 0.9 or newer. Removing a declaration deletes its lock records
  and installed prefix after confirmation
- Show workspace-wide lockfile status and its reported reason, update or repair
  the lockfile explicitly, and install a selected environment with `--locked`.
  Missing or stale locks stop installation without solving
- Export CycloneDX SBOMs for declared workspace environments and platforms
  directly from `conda.lock`, without installing an environment, with optional
  reproducible output
- Show conda-workspaces manifest validation failures in the Problems panel and
  clear them when the manifest is corrected, removed, or no longer owned
- Preview locked Linux workspace image recipes and included files without
  Docker, then build to the local Docker image store or an OCI archive through
  cancellable VS Code Tasks
- Recommend conda-workspaces 0.11.1 or newer for multi-platform locking to avoid
  incorrect platform records when regenerating a lock after installation

## 0.7.0

- Export selected Conda Code environments as CycloneDX 1.7 JSON through
  conda-sboms 0.3.0 or newer, using the owning conda installation for regular
  environments and the configured primary conda installation for workspaces
- Accept `cx` and `cxz` conda-express delegates from the Conda Code setting,
  `CONDA_EXE`, or `python.condaPath` without searching for them on `PATH`
- Refuse workspace package changes when the project, manifest, or environment
  ownership changes during the safety refresh
- Keep **Find workspaces** from offering a lower-priority manifest when another
  provider owns the higher-priority manifest in the same directory

## 0.6.1

- Rename **Find conda workspace projects** to **Find workspaces** and use
  Pixi-aligned workspace terminology throughout the extension and documentation

## 0.6.0

- Use the complete conda-workspaces snapshot when available, reducing workspace
  environment discovery to one conda process and reusing its package records
- Route new dependencies to the selected workspace environment when supported
- Remove direct workspace dependencies and update direct conda dependencies at
  their reported declaration locations, with confirmation before changing a
  shared declaration
- Keep conda-workspaces 0.7 compatibility when complete snapshots or
  declaration locations are unavailable
- Refuse ambiguous zero-feature package additions with 0.7 metadata instead of
  changing a declaration an isolated environment may not inherit
- Show a VS Code progress notification while package changes are applied
- Prompt for one complete conda package specification when Python Environments
  opens **Manage Packages** without an explicit package change
- Expose conda shell activation and deactivation for workspace environments,
  targeting each environment's exact installed prefix
- Add **Find conda workspace projects** to the Python Environments project
  creator flow, validating selected manifests before registration
- Limit file and project refreshes to the affected registered workspaces while
  retaining global environment reconciliation

## 0.5.0

- Create and select regular named environments directly from supported project
  files through an editor-title action with native progress reporting
- Run tasks declared by a confirmed conda-workspaces manifest through an
  editor-title action and native VS Code Tasks
- Mark workspace dependencies as direct or transitive and list direct
  dependencies first
- Add focused light-theme demos for regular environment creation and workspace
  task execution, with clearer documentation of how Conda Code, Python
  Environments, conda-workspaces, and VS Code Tasks fit together

## 0.4.0

- Exclude conda-exec cache prefixes from regular discovery, explicit resolution,
  and workspace routing across `CONDA_EXEC_HOME`, platform-default roots, and
  filesystem aliases
- Refresh the README and GitHub Pages experience with clearer setup guidance,
  navigation, and section landing pages

## 0.3.0

- Discover multiple conda installations, match Base, Named, and Prefix
  classification, load activation hooks from each owning installation, and
  route package changes and safe deletion through each owning `conda` executable
- Keep ordinary regular-environment refresh process-free, reuse unchanged
  filesystem discovery, coalesce overlapping refreshes, and load cached conda
  details through nonblocking background enrichment
- Watch and fingerprint configuration files reported by conda, conda
  environment inputs, and executable identity, then force one coalesced
  background enrichment after changes, with explicit refresh and cache-age
  fallbacks
- Use only owning `conda` executables for operations and keep removal and
  provider exclusions safe across custom environment directories and path
  aliases

## 0.2.1

- Show installed packages under environments with Python Environments 1.36

## 0.2.0

- Expose conda-workspaces tasks through the native VS Code task interface and
  honor the selected Conda Code workspace environment
- Add the official conda logo as the extension icon

## 0.1.1

- Avoid spawning a `conda` process for every Python environment resolution request

## 0.1.0

- Add a conda environment and package provider
- Add named and prefix environment discovery, creation, scoped selection, and
  execution
- Remove named and project `.conda` environments with base-installation protection
- Add conda-workspaces as a project-aware lifecycle and package overlay
- Exclude the active conda-global tool root and Pixi-owned prefixes
- Refuse changes when multiple workspace manifests report the same prefix
- Retain unaffected environments when one workspace environment cannot be inspected
- Add bounded, shell-free `conda` command execution with option-delimited specs
- List conda-pypi records while omitting raw pip records
- Create regular named environments from project-root `environment.yml`,
  `environment.yaml`, CEP 23 explicit specifications, and conda-lockfiles inputs
- Add MyST and Sphinx Design documentation organized with Diátaxis and published
  through GitHub Pages
- Add secretless, tag-gated GitHub and Visual Studio Marketplace releases
- Add parser, command, environment lifecycle, and package cache tests
