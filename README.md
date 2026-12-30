# SheetDiff — Excel (`.xlsx`) Editor, Git Visual Diff & Data Guard

Stop seeing **`Binary file cannot be rendered`** every time an `.xlsx` spreadsheet changes in Git.

**SheetDiff** turns VS Code, Cursor, and Windsurf into a fast, 100% local spreadsheet editor and **cell-by-cell Git visual diff engine** for `.xlsx`, `.xls`, `.ods`, `.xlsm`, `.csv`, and `.tsv` files — built for developers, data engineers, financial analysts, and game designers.

![SheetDiff Git Visual Diff](./media/hero-diff.png)

---

## Why Teams Switch to SheetDiff

- **Instant Native Grid Editor (100% Free Forever)**: Open multi-sheet `.xlsx`, `.xls`, `.ods`, `.csv`, and `.tsv` files in `<80ms` with native Dark/Light IDE theme support, sticky frozen header row, column sort, instant search filter, formula bar inspection, and non-destructive saving (`Ctrl+S` / `Cmd+S` + full Undo/Redo).
- **Git Cell-by-Cell Visual Diff (Smart Primary-Key Alignment)**: Click the diff icon next to any modified `.xlsx` in your **Git Source Control** panel (or right-click two workbooks in Explorer). Unlike naive row-index scripts that break when a single row is inserted, SheetDiff auto-aligns rows by Primary Key (`id`, `sku`, `code`) or Patience sequence anchors — highlighting **exact `old → new` cell values** and **`fx` formula edits**.
- **GitHub / GitLab Pull Request Markdown Diffs**: Copy a clean Markdown diff table of changed cells in one click and paste it straight into your Pull Request review.
- **Pre-Commit Formula & Schema Integrity Guard**: Catch `#REF!`, `#DIV/0!`, dangling cross-sheet links, duplicate primary keys, and string typos inside numeric columns *before* committing broken configs to production.
- **Typed Developer Export (`SQL`, `TypeScript`, `JSON`)**: Convert worksheets directly into `CREATE TABLE + INSERT INTO` SQL migrations, `export interface` TypeScript modules, or clean typed JSON.

![SheetDiff Multi-Sheet Editor](./media/hero-editor.png)

---

## Quick Start

1. **Edit Any Workbook**: Click any `.xlsx`, `.xls`, or `.ods` file in Explorer (or right-click `.csv` / `.tsv` → **Open in Spreadsheet Canvas**). Double-click any cell or use the top Formula Bar (`=SUM(C2:C20)`), then press `Ctrl+S` / `Cmd+S`.
2. **Git Visual Diff**: Modify an `.xlsx` file in a Git repository and click the **`$(diff)` Git Visual Diff Workbook** icon in the Source Control panel (or run `SheetDiff: Git Visual Diff Workbook` from the Command Palette).
3. **Compare Any Two Files**: Right-click your baseline `.xlsx` → **Select Workbook for Compare**, then right-click the second `.xlsx` → **Compare Workbook with Selected**.

---

## Free vs. SheetDiff Pro

| Capability | Free Community | SheetDiff Pro |
| :--- | :--- | :--- |
| Multi-sheet `.xlsx / .xls / .ods / .csv / .tsv` visual grid editor | **Unlimited Free** | **Unlimited** |
| Search, sort, freeze header row, formula bar & lossless local save | **Unlimited Free** | **Unlimited** |
| Smart Key-Aligned Git Visual Workbook Diff & Two-File Compare | **3 Full Runs Included** | **Unlimited** |
| One-Click GitHub / GitLab PR Markdown Diff Summary | Trial Included | **Unlimited** |
| Multi-Sheet Broken Formula (`#REF!`) & Schema Integrity Auditor | Preview Top Issues | **Unlimited** |
| Batch Typed `SQL`, `TypeScript Interface` & `JSON` Developer Export | Schema Preview | **Unlimited** |

---

## 100% Local Privacy Guarantee

- **Your spreadsheets never leave your computer.** All parsing, cell editing, Git diffing, formula auditing, and SQL/TypeScript generation execute locally inside your IDE extension host.
- Anonymous feature counters strictly respect VS Code's global `telemetry.telemetryLevel` and `sheetdiff.telemetryEnabled` settings, and never transmit file names, paths, or cell contents.

---

## Extension Settings

- `sheetdiff.freezeHeaderRow` *(default: `true`)* — Freeze row 1 as a sticky column header bar.
- `sheetdiff.maxPreviewRows` *(default: `50000`)* — Max rows rendered per worksheet in the virtualized canvas.
- `sheetdiff.diffKeyColumn` *(default: `""`)* — Optional primary key column name (e.g. `id` or `sku`) for Git row alignment; auto-detected when blank.
- `sheetdiff.telemetryEnabled` *(default: `true`)* — Enable/disable strictly anonymous feature usage counters.
