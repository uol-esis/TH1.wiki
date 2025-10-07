# 01_Architecture

**TH1** is a modular backend engine for **data processing, transformation, and table structure management**.  
It is designed to unify heterogeneous data sources such as Excel and CSV files, standardize their structures, and
automatically prepare them for database storage and analysis.

### Purpose

TH1 provides a consistent and automated way to:

- Convert, validate, and normalize tabular data from various sources
- Automatically infer and manage database table structures
- Streamline research and administrative data pipelines
- Generate reports on data quality and structure integrity

### Core Features

- **File Processing:** Import Excel and CSV files and convert them into normalized `String[][]` arrays for internal
  processing.
- **Converter Layer:** Apply configurable transformation logic to clean and reformat data (e.g., pivot normalization,
  header removal, carry-forward logic).
- **Table Structure Management:** Automatically infer or update table schemas from transformed data.
- **Database Integration:** Persist data and generated structures directly to the database.
- **Reporting System:** Produce detailed reports about data quality, missing values, and inconsistencies.
- **REST API Interface:** Access all operations through clearly defined endpoints (generation, preview, conversion,
  reporting).

## Core Components

### 1. File Processing

- Reads Excel and CSV files.
- Converts files into **`String[][]` arrays** for internal processing.
- Validates and normalizes data for consistent formatting.
- Passes the data to the Converter Layer for transformation.

### 2. Converter Layer

- Transforms the `String[][]` tables according to configuration definitions.
- Supports multiple converter types, such as:
    - **Pivot-Matrix Converter** (block separation, carry-forward, column removal).
- Passes transformed data to the Table Structure Logic.

### 3. Table Structure Logic

- Analyzes the transformed data.
- Automatically generates the **internal table structure**, including:
    - Column metadata
    - Data blocks and keys
- Provides this structure as the foundation for database table creation.
- Sends this structure back to the Converter Layer when required.

### 4. Database Table Creation Logic

- Creates database tables based on the generated table structure and transformed data.
- Ensures all columns, data types, and logical blocks are correctly represented in the database.

