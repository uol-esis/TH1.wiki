**TH1nk** is a modular backend engine for **data processing, transformation, and table structure management**. It is designed to unify heterogeneous data sources such as Excel and CSV files, standardize their structures, and
automatically prepare them for database storage and analysis.

## 1.1 Purpose

TH1nk provides a consistent and automated way to:

- Convert, validate, and normalize tabular data from various sources
- Automatically infer and manage database table structures
- Streamline research and administrative data pipelines
- Generate reports on data quality and structure integrity

## 1.2 Core Workflow

1. **Generate (`/generate`):** Upload a file to receive an initial `TableStructure` blueprint containing automatically
   detected reports and suggested transformations.
2. **Refine:** Manually adjust the `TableStructure` by adding or modifying **Converter Structures** (transformations) to
   meet specific data cleaning requirements.
3. **Convert (`/converter`):** Execute the refined `TableStructure` against the data to produce the final, cleaned
   output.

## 1.3 Core Features

- **File Processing:** Import Excel and CSV files and convert them into normalized `String[][]` arrays for internal
  processing.
- **Converter Layer:** Apply configurable transformation logic to clean and reformat data (e.g., pivot normalization,
  header removal, carry-forward logic).
- **Table Structure Management:** Automatically infer or update table schemas from transformed data.
- **Database Integration:** Persist data and generated structures directly to the database.
- **Reporting System:** Produce detailed reports about data quality, missing values, and inconsistencies.
- **REST API Interface:** Access all operations through clearly defined endpoints (generation, preview, conversion,
  reporting).

## 1.4 Key Data Models

| Model | Purpose | Composition |
| :--- | :--- | :--- |
| **`TableStructure`** | The **definitive blueprint** for data transformation. | An array of **`Converter Structures`** (data modifications) and **`Report Structures`** (issue identification). |
| **Converter Structures** | Defines an operation. Examples: `MERGE_COLUMNS`, `PIVOT_MATRIX`, `REMOVE_HEADER`, `TRANSPOSE_MATRIX`. |
| **Report Structures** | Identifies issues or characteristics. Examples: `GROUPED_HEADER`, `EMPTY_ROW`, `COLUMN_TYPE_MISMATCH`. |

## 1.5 Core Components

### File Processing

- Reads Excel and CSV files.
- Converts files into **`String[][]` arrays** for internal processing.
- Validates and normalizes data for consistent formatting.
- Passes the data to the Converter Layer for transformation.

### Converter Layer

- Transforms the `String[][]` tables according to configuration definitions.
- Supports multiple converter types, such as:
    - **Pivot-Matrix Converter** (block separation, carry-forward, column removal).
- Passes transformed data to the Table Structure Logic.

### Automated Table Structure Creation

- Analyzes the transformed data.
- Automatically generates the **internal table structure**, including:
    - Column metadata
    - Data blocks and keys
- Provides this structure as the foundation for database table creation.
- Sends this structure back to the Converter Layer when required.

### Database Table Creation

- Creates database tables based on the generated table structure and transformed data.
- Ensures all columns, data types, and logical blocks are correctly represented in the database.

