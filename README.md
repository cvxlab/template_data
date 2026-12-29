# 1. Dataset overview

`template_data` provides a starting structure for research databases used in modelling activities. When creating a database from this template, replace this introduction and complete the placeholders below.

[Replace this paragraph with the purpose of the database, its geographical and temporal coverage, and the intended applications.]

**Current representation:** [Describe the accounting boundaries, classifications and main extensions available in this branch.]

**Maintainer:** [Name or team]. **Status:** [Experimental / checked / released].

This template supports Excel, Power Query and scripted workflows. Complete the placeholders for each database. Record substantive changes in Section 4 and keep the description of the current dataset up to date.

## 1.1. Creating a database repository from this template

1. Ensure the intended template files have been committed and pushed to `main` on GitHub. Repository generation uses the files published online.
2. Open [cvxlab/template_data](https://github.com/cvxlab/template_data) and select **Use this template > Create a new repository**.
3. Choose the owner (for example, `cvxlab`), a name for the database and its visibility.
4. Leave **Include all branches** unchecked and select **Create repository from template**.
5. Clone the new repository to your computer. Replace the template introduction and placeholders with the database's purpose, sources, reconstruction procedure and outputs; remove this guidance subsection when it is no longer needed.
6. Add the source snapshots and processing files to the appropriate folders, document the transformations and commit the database-specific work to the new repository. Create subsequent development branches within that repository.

The generated repository has its own history, starting with a single initial commit. Later changes to `template_data` do not update existing repositories automatically. Adopt useful improvements selectively while preserving database-specific documentation.

See the [GitHub guide to creating a repository from a template](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template).

## 1.2. Source data

Keep an unchanged snapshot of each input in `raw_data/` when its redistribution terms and size permit. Retain the source URL as provenance. A raw input is the file as received, which may itself be an estimated or processed statistical product.

When a file cannot be included, record an access-controlled or persistent location, its exact version and retrieval procedure. State if the input cannot be recovered. An unversioned URL alone does not identify a reproducible input. Store new source releases separately rather than overwriting earlier snapshots.

Repeat this entry for each source:

```text
Source ID: [SRC-001]
Provider and dataset: [...]
Release, reference period and coverage: [...]
Original URL: [...]
Snapshot path or persistent location: [...]
Acquired on: [YYYY-MM-DD]
File SHA-256: [...]
Units, valuation and source conventions: [...]
Access and redistribution terms: [...]
```

The template is provided under the [Apache License 2.0](LICENSE). Document the licences for new project material and third-party data separately; record source-specific terms in each source entry.

# 2. Repository organisation and data meaning

```text
raw_data/        Unchanged source snapshots
mappings/        Curated classifications, concordances and allocation assumptions
processing/      Transformation workbooks, queries, scripts and intermediate calculations
processed_data/  Prepared database tables, independent of a particular model's input layout
model_inputs/    Exports prepared for an identified model and input schema
checks/          Validation procedures and reports
```

The `.gitkeep` files preserve otherwise empty folders and can be removed once the folders contain project files. Use repository-relative paths where possible; document any local path configuration.

## 2.1. Tables and identifiers

Document table orientation, stable identifiers and labels, units, valuation, and the treatment of imports, missing values and structural zeros. Distinguish observed inputs, estimates and analyst assumptions. Describe any normalisation from transactions to coefficients.

***Table 1.** Dictionary of the tables provided by this database. Add one row per table.*

| Table / location | Meaning and dimensions | Units and valuation | Identifiers and missing-value rules |
| --- | --- | --- | --- |
| [Name and path] | [Flow, coefficient or stock; row/column or long-table dimensions] | [Unit, reference prices and denominator where relevant] | [Keys, coverage and interpretation of omitted entries] |

# 3. Reconstruction procedure

Specify the software and versions required: [Excel edition and relevant features, Python environment, or other dependencies]. Document any required access to sources and machine-specific settings.

Replace the following outline with the actual procedure:

1. Retrieve or locate the inputs listed in Section 1.2 and verify their identity.
2. Apply the active transformations in dependency order, naming the files, queries or commands involved. State every manual input and the required refresh, recalculation and saving order across workbooks.
3. Generate the prepared tables and model exports, run the checks, and save the validation report and identifiers of the outputs used.

An existing output file does not establish that the full sequence has been rerun. Record the date of the last complete reconstruction, the configuration used and any steps that remain manual or unverified: [...].

# 4. Transformations and methodological changes

Maintain a current summary and add a record for each substantive methodological change. Routine formatting changes do not need a record. If a method is replaced, retain its record, mark it as superseded and identify its replacement. Execution order follows dependencies, not necessarily the order in which changes were introduced.

***Table 2.** Current transformation summary. Replace the placeholder with actual records.*

| ID | Purpose | Status | Depends on | Record |
| --- | --- | --- | --- | --- |
| [TR-001] | [Short description] | [Experimental / applied / superseded] | [Source and transformation IDs] | [Section 4.1] |

## 4.1. [TR-001]: [Transformation title]

**Status and date:** [Experimental / applied / superseded; YYYY-MM-DD].

**Starting point and dependencies:** [Source versions, previous transformations and, where relevant, the originating branch and base commit].

**Purpose and nature of change:** [New evidence, correction, accounting representation, disaggregation or scenario assumption; explain the scientific reason].

**Method and assumptions:** [Equations or allocation rules, additional evidence, estimates, affected coverage and uncertainty].

**Implementation:** [Files, sheets, queries, parameters or functions; distinguish editable inputs from generated outputs].

**Checks and results:** [Expected invariants or legitimate changes, checks actually performed, tolerances, observed outcomes and unresolved issues. Do not label planned checks as passed].

**Output and model consequences:** [Tables and identifiers changed, interpretation, compatibility and known limitations].

**Replacement or related records:** [IDs, or not applicable].

# 5. Outputs and model compatibility

Describe the prepared dataset and each model export: [Files, purpose, input schema, units, required classifications and supported applications]. Name the conversion procedure from `processed_data/` to `model_inputs/`, including any reordering, aggregation or conversion from flows to coefficients.

For a reproducible study, record the exact dataset commit or release, transformation configuration, exported files and checksums, conversion procedure version, model commit, software versions and run configuration. Record the dataset commit in the consuming model or run record; the branch name alone does not identify an immutable state.

For related models and studies, provide links and explain their compatibility: [...]. State limitations and changes that would require regenerating or adapting the model inputs: [...].
