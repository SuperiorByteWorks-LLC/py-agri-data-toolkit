# Agricultural Data Toolkit

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.13](https://img.shields.io/badge/python-3.13-blue.svg)](https://www.python.org/downloads/)
[![Poetry](https://img.shields.io/badge/dependency%20manager-Poetry-blue)](https://python-poetry.org/)
[![PyPI](https://img.shields.io/pypi/v/agri-data-toolkit.svg)](https://pypi.org/project/agri-data-toolkit/)

> A Python toolkit for acquiring, processing, and analyzing US agricultural datasets for row crop intelligence and precision agriculture applications.

## Overview

This is a minimal template repository containing only the essential files needed to use the **agri-data-toolkit** Python package. 

For the full project including course materials, comprehensive documentation, and startup blueprint, see the [main repository](https://github.com/SuperiorByteWorks-LLC/agri-data-toolkit).

---

## Installation

### From PyPI (Recommended)

The easiest way to install the toolkit is via pip:

```bash
pip install agri-data-toolkit
```

This installs the latest stable release from PyPI along with all dependencies.

### Prerequisites

- **Python**: 3.13+
- **Operating System**: Ubuntu LTS 20.04+ (recommended) or compatible Linux/macOS/Windows
- **Disk Space**: 10GB+ (for sample datasets)
- **Memory**: 8GB RAM recommended

### From Source (Development)

If you want to modify the toolkit or contribute:

```bash
# Clone this template repository
git clone https://github.com/SuperiorByteWorks-LLC/py-agri-data-toolkit.git
cd py-agri-data-toolkit

# Install with Poetry (recommended for development)
cd agri-data-toolkit
poetry install

# Or install with pip in editable mode
pip install -e .
```

---

## Quick Start

### 1. Download Sample Field Boundaries

```python
from agri_toolkit.downloaders import FieldBoundaryDownloader

# Initialize downloader with default config
downloader = FieldBoundaryDownloader(config="agri-data-toolkit/config/default_config.yaml")

# Download ~200 row-crop fields across US regions
fields = downloader.download(count=200, regions=["corn_belt", "great_plains"])

print(f"Downloaded {len(fields)} field boundaries")
```

### 2. Enrich with Soil Data

```python
from agri_toolkit.processors import SpatialProcessor

# Initialize spatial processor
processor = SpatialProcessor()

# Join SSURGO soil data
fields_with_soil = processor.join_soil_data(fields, soil_source="ssurgo")

print(f"Enriched with soil attributes: {fields_with_soil.columns.tolist()}")
```

### 3. Export for Analysis

```python
# Export to GeoJSON for GIS analysis
processor.export(
    fields_with_soil, 
    format="geojson", 
    output="data/processed/fields_with_soil.geojson"
)

# Or export to CSV for tabular analysis
processor.export(
    fields_with_soil,
    format="csv",
    output="data/processed/fields_with_soil.csv"
)
```

---

## Using the Utility Scripts

This template includes helpful scripts in the `scripts/` directory:

### Generate Sample Field Boundaries

```bash
python scripts/generate_sample_field_boundaries.py --count 200 --output data/sample_fields.geojson
```

### Generate Test Maps

```bash
python scripts/generate_test_map.py --input data/sample_fields.geojson --output maps/test_map.html
```

---

## Key Features

- **Field Boundaries**: Vector polygons for ~200 row-crop fields across the US
- **Soil Data**: NRCS SSURGO soil survey attributes (organic matter, pH, texture, drainage)
- **Weather & Climate**: Time-series data from NASA POWER and NOAA stations
- **Satellite Imagery**: Multispectral imagery from Sentinel-2 and Landsat
- **Crop Classification**: USDA Cropland Data Layer for crop type identification
- **Data Validation**: Built-in checks for completeness and quality
- **Export Formats**: GeoJSON, Shapefile, GeoParquet, CSV

---

## Documentation

### Essential Guides

| Document | Description |
|----------|-------------|
| [Installation Guide](agri-data-toolkit/docs/installation.md) | Detailed setup instructions |
| [Quick Start](agri-data-toolkit/docs/quickstart.md) | Step-by-step tutorial |
| [API Reference](agri-data-toolkit/docs/api_reference.md) | Complete API documentation |
| [Data Sources](agri-data-toolkit/docs/data_sources.md) | Information about data sources |
| [Publishing](agri-data-toolkit/docs/publishing.md) | For maintainers: PyPI publishing guide |

### Configuration

Edit `agri-data-toolkit/config/default_config.yaml` to customize:
- Data download paths
- API endpoints and rate limits
- Processing parameters
- Export settings

---

## Project Structure

```
py-agri-data-toolkit/
├── agri-data-toolkit/          # Main Python package
│   ├── src/agri_toolkit/       # Source code
│   │   ├── downloaders/        # Data download modules
│   │   ├── processors/         # Data processing modules
│   │   ├── exporters/          # Export modules
│   │   └── utils/              # Utility functions
│   ├── config/                 # Configuration files
│   ├── docs/                   # Package documentation
│   ├── examples/               # Example notebooks
│   ├── tests/                  # Test suite
│   └── pyproject.toml          # Poetry configuration
├── scripts/                    # Utility scripts
│   ├── generate_sample_field_boundaries.py
│   └── generate_test_map.py
├── LICENSE                     # MIT License
└── README.md                   # This file
```

---

## Data Workflow Example

```python
from agri_toolkit.downloaders import (
    FieldBoundaryDownloader,
    SoilDataDownloader,
    WeatherDataDownloader
)
from agri_toolkit.processors import SpatialProcessor
from agri_toolkit.exporters import DataExporter

# 1. Download field boundaries
fields = FieldBoundaryDownloader().download(count=200)

# 2. Download and join soil data
soil = SoilDataDownloader().download_ssurgo(fields)
fields_enriched = SpatialProcessor().join_soil_data(fields, soil)

# 3. Download weather data for field locations
weather = WeatherDataDownloader().download_nasa_power(fields_enriched, years=2020-2024)

# 4. Export integrated dataset
DataExporter().export(fields_enriched, format="geojson", output="integrated_data.geojson")
```

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## Support

- **Issues**: [github.com/SuperiorByteWorks-LLC/agri-data-toolkit/issues](https://github.com/SuperiorByteWorks-LLC/agri-data-toolkit/issues)
- **Documentation**: See `agri-data-toolkit/docs/` directory
- **Main Repository**: [github.com/SuperiorByteWorks-LLC/agri-data-toolkit](https://github.com/SuperiorByteWorks-LLC/agri-data-toolkit)

---

## Contributing

This is a template repository. For contributing to the main project, please see the [Contributing Guide](agri-data-toolkit/docs/contributing.md) in the main repository.
