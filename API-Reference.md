The API provides a comprehensive set of endpoints for managing and transforming tabular data structures, including conversion, structure generation, and data manipulation operations.

## 1. Access

The API uses **OAuth** for authorization.

| Property | URL                                                                                         |
| :--- |:--------------------------------------------------------------------------------------------|
| **OAuth AuthorizationUrl** | `https://pg-doener-dev.virt.uni-oldenburg.de:8085/realms/th1/protocol/openid-connect/auth`  |
| **TokenUrl** | `https://pg-doener-dev.virt.uni-oldenburg.de:8085/realms/th1/protocol/openid-connect/token` |

---

## 2. Endpoints (Default)

The API provides endpoints primarily focused on `table-structures` and `converter` functions.

### Table Structure Management

| Endpoint | Method | Description | Parameters |
| :--- | :--- | :--- | :--- |
| `/table-structures` | **POST**  | Create a new table structure. | `TableStructure` (Body)  |
| `/table-structures/generate` | **POST**  | Generate a table structure from a file and return the result as JSON.  | `file` (Form), `settings` (Form), `page` (Query)  |
| `/table-structures` | **GET** | Get all table structures (returns an array of `TableStructureSummary`). | None |
| `/table-structures/{id}` | **GET** | Get a specific table structure by its ID. | `id` (Path) |
| `/table-structures/{id}` | **PUT** | Update an existing table structure by ID. | `id` (Path), `TableStructure` (Body) |
| `/table-structures/{id}` | **DELETE**  | Delete a table structure by its ID.  | `id` (Path) |
| `/feedback` | **POST** | Submit feedback. | `Feedback` (Body)  |

### Table Conversion and Preview

| Endpoint | Method | Description | Parameters |
| :--- | :--- | :--- | :--- |
| `/converter/{tableStructureId}` | **POST** | Convert a table using a saved structure and save it to the database.  | `tableStructureId` (Path), `file` (Form), `mode` (Query)  |
| `/converter/file` | **POST** | Convert a table and return the result as a file (`application/octet-stream`).  | `file` (Form), `tableStructure` (Form), `page` (Query) |
| `/converter/preview` | **POST** | Convert a table and return a **preview** of the result (list of strings). | `file` (Form), `tableStructure` (Form), `limit` (Query), `page` (Query)  |

---

## 3. Key Data Models (Converters & Reports)

The API heavily relies on **Converter Structures** (`Structure`) to define transformations and **Reports** to highlight potential issues. The `converterType` is a key discriminator field in all structures[cite: 680, 708, 726, 752, 773, 783, 791, 820, 826, 833, 841].

### Converter Structures (`ConverterType` values)

These structures are used within a **`TableStructure`** to apply data transformations:

* **`ADD_HEADER_NAME`**: Replaces the first row with specified header names (modes: `REPLACE_FIRST_ROW`, `INSERT_AT_TOP`). 
* **`FILL_EMPTY_ROW`**: Fills empty cells in specified rows with the value from the last non-empty cell.
* **`MERGE_COLUMNS`**: Merges specified columns into a single column.
* **`PIVOT_MATRIX`**: Removes columns from a pivot matrix, supports data blocks (`blockIndices`) and carrying forward key values (`keysToCarryForward`).
* **Removal Structures**:
    * **`REMOVE_COLUMN_BY_INDEX`** / **`REMOVE_ROW_BY_INDEX`**: Removes columns/rows by their index.
    * **`REMOVE_HEADER`** / **`REMOVE_FOOTER`**: Removes initial/final rows of the table based on a `threshold` of invalid (empty by default) values.
    * **`REMOVE_GROUPED_HEADER`**: Restructures a table to remove complex, grouped headers.
* **`REPLACE_ENTRIES`**: Replaces entries matching a `search` string or `regexSearch` with a `replacement` value within a specified area.
* **`SPLIT_CELL`**: (Implied, mentioned in `ConverterType` enum) Splits cell content.
* **`TRANSPOSE_MATRIX`**: Transposes the given matrix.

### Report Structures (`ReportType` values)

These reports identify potential data issues in the table:

* **`COLUMN_TYPE_MISMATCH`**: Entries in a column are not of the same type.
* **`GROUPED_HEADER`**: The table contains a complex, grouped header.
* **`EMPTY_HEADER`** / **`EMPTY_ROW`** / **`EMPTY_COLUMN`**: Indicates an empty column header, row, or column.
* **`MISSING_ENTRY`**: A specified cell is empty while other cells in the same row are not.
* **`MERGEABLE_COLUMNS`**: Columns are suitable for merging (one is empty where others have data).
* **`SUM`**: Indicates that specified rows/columns have sum entries.
* **`TRANSPOSE_MATRIX`**: Indicates a matrix is detected as transposed. 