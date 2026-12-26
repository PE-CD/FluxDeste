# FluxDeste

> Independent repository to record, document, and track packaging, translation, testing, and technical contribution activities related to the **Debian**, **Arch Linux**, and **Gentoo** GNU/Linux distributions.

## Scope and Organization

Documents *upstream* contributions, translations, packaging, testing, and technical documentation within the **Debian**, **Arch Linux**, and **Gentoo** ecosystems, keeping external contributions separate from personal studies, experiments, and configurations.

> **Note:** The examples provided serve as adaptable references, not as mandatory procedures.

## Out of Scope

- Does not officially represent **Debian**, **Arch Linux**, or **Gentoo**, nor replace their contribution channels, wikis, or bug tracking systems.

- No entry implies *upstream* approval, acceptance, or integration without verifiable evidence.

- The documented procedures do not constitute mandatory requirements for other contributors.

- The examples do not guarantee compatibility with versions other than those documented.

## Repository Structure

```text
FluxDeste/
├── README.md
├── README.pt-BR.md
├── LICENSE
├── LICENSE-DOCS
│
├── debian/
│   ├── packaging/
│   ├── translations/
│   └── testing/
│
├── arch/
│   ├── packaging/
│   └── testing/
│
├── gentoo/
│   ├── packaging/
│   ├── translations/
│   └── testing/
│
├── upstream/
│   ├── debian/
│   ├── arch/
│   └── gentoo/
│
├── docs/
│   ├── en/
│   └── pt-BR/
│
└── personal/
    ├── studies/
    ├── experiments/
    └── configurations/
```

> **Note:** Git does not track empty directories. When implementing this structure, include real files or small `README.md` files explaining the purpose of each directory. Do not duplicate recipes and patches inside `upstream/`; record references to the original files instead.

## Packaging, Translation, and Testing

### Debian

- **Packaging:** Debian source packages, `debian/` packaging metadata, `debhelper`, `dpkg-buildpackage`, and `sbuild` for package builds.
- **Quality Assurance:** `lintian` for static package analysis and `piuparts` for installation, upgrade, and removal testing.
- **Localization:** Debian Description Translation Project (DDTP), including the DDTSS web interface, `gettext`, and `po-debconf`.
- **Dependency Analysis:** Relationships between source packages, binary packages, and package dependencies.

### Arch Linux

- **Packaging:** `PKGBUILD` files, `makepkg`, package metadata, and patches.
- **Quality Assurance:** `namcap` for `PKGBUILD` and package analysis.
- **Build Environments:** Clean chroot builds and package validation.
- **Repository Integration:** The AUR is a community repository of build recipes, not an official binary package repository; AUR packaging conventions and contribution workflows.

### Gentoo

- **Packaging:** Ebuilds, overlays, and package patches.
- **Package Management:** Portage as the package manager and `emerge` as the command-line interface for installing and building packages.
- **Configuration:** `USE` flags and package-specific configuration.
- **Quality Assurance:** `pkgcheck` for ebuild and repository checks.
- **Build Validation:** Package compilation, dependency resolution, and installation testing.

## Personal Studies and Experiments

This section contains personal configurations, experimental packaging work, and technical studies that have not necessarily been submitted to upstream projects.

Materials in this section must remain distinguishable from officially submitted upstream contributions.

## Upstream Contribution Records

The `upstream/` directory contains references and records of contributions submitted to external projects. Records may include:

- Bug reports and issue identifiers.
- Merge requests and pull requests.
- Patch submission references.
- Translation submissions.
- Review discussions and maintainer feedback.
- Verified acceptance or integration records.

Contribution statuses must be supported by verifiable references. Submission, review, acceptance, and integration must be recorded as distinct states.

## Technical Documentation

The `docs/` directory contains technical references, procedures, and examples for contributors at different experience levels.

Documentation should identify:

- Relevant tools and their purposes.
- Supported distributions and versions.
- Build and runtime dependencies.
- Testing environments and procedures.
- Known limitations and compatibility constraints.
- Verification results and reproducibility requirements.

Examples are intended for adaptation and learning. Official project documentation and contribution policies take precedence.

## Contribution Guidelines

The following guidelines are planned and will be documented as the repository matures:

- Policy for submitting changes.
- Commit message conventions.
- Documentation requirements.
- Minimum evidence required to declare tests complete.
- Provenance and attribution policy.
- Review process for materials.

## Licensing and Maintenance

- **Project-owned code and automation scripts** (`automation/`, helper scripts): Licensed under [`GPL-3.0-or-later`](LICENSE) (SPDX: `GPL-3.0-or-later`).
- **Technical Documentation and Guides** (`docs/`, `README.md`, `README.pt-BR.md`): Licensed under [`CC-BY-SA-4.0`](LICENSE-DOCS) (SPDX: `CC-BY-SA-4.0`).
- **Third-Party Materials and Packaging Metadata** (`PKGBUILD`, `ebuild`, `debian/` packaging metadata, patches, and upstream files): Retain their original licensing terms and attribution requirements. Their inclusion does not imply relicensing under the project's default licenses. Do not automatically assign the FluxDeste license to third-party materials.
- **Maintainer:** PE-CD ([@PE-CD](https://github.com/PE-CD)).
- **Status:** Initial documentation structure under development.

For clarity, `debian/` is the packaging directory of a Debian source package. It contains control files, build rules, patches, and other metadata that may have different provenance and licenses.

### SPDX License Headers

Include the appropriate SPDX identifier comment in applicable files when supported by the file syntax:

- **Shell:**

```sh
# SPDX-License-Identifier: GPL-3.0-or-later
```

- **Python:**

```python
# SPDX-License-Identifier: GPL-3.0-or-later
```

- **C/C++:**

```c
/*
 * SPDX-License-Identifier: GPL-3.0-or-later
 */
```

- **Markdown:**

```markdown
<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
```

For files such as `PKGBUILD` and `ebuild`, use comments compatible with their syntax.

SPDX headers identify the declared license but do not prove authorship or rights over incorporated materials.
