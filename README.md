# Agricultural Data Toolkit

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.13](https://img.shields.io/badge/python-3.13-blue.svg)](https://www.python.org/downloads/)
[![Poetry](https://img.shields.io/badge/dependency%20manager-Poetry-blue)](https://python-poetry.org/)
[![PyPI](https://img.shields.io/pypi/v/agri-data-toolkit.svg)](https://pypi.org/project/agri-data-toolkit/)

> A Python toolkit for acquiring, processing, and analyzing US agricultural datasets for row crop intelligence and precision agriculture applications.

## Overview

This is a minimal template repository containing only the essential files needed to use the agri-data-toolkit Python package. For the full project including course materials and documentation, see the [main repository](https://github.com/SuperiorByteWorks-LLC/agri-data-toolkit).

## Installation

### From PyPI (Recommended)

```bash
pip install agri-data-toolkit
```

### From Source

```bash
# Clone this template
git clone https://github.com/SuperiorByteWorks-LLC/py-agri-data-toolkit.git
cd py-agri-data-toolkit

# Install with Poetry
cd agri-data-toolkit
poetry install
```

## Quick Start

```python
from agri_toolkit.downloaders import FieldBoundaryDownloader
from agri_toolkit.processors import SpatialProcessor

# Download field boundaries
downloader = FieldBoundaryDownloader(config="config/default_config.yaml")
fields = downloader.download(count=200, regions=["corn_belt", "great_plains"])

# Process and integrate soil data
processor = SpatialProcessor()
fields_with_soil = processor.join_soil_data(fields, soil_source="ssurgo")

# Export for analysis
processor.export(fields_with_soil, format="geojson", output="data/processed/fields_with_soil.geojson")
```

## Documentation

See the `agri-toolkit/docs/` directory for:
- [Installation Guide](agri-toolkit/docs/installation.md)
- [Quick Start](agri-toolkit/docs/quickstart.md)
- [API Reference](agri-toolkit/docs/api_reference.md)
- [Data Sources](agri-toolkit/docs/data_sources.md)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

For issues and feature requests, please use the [main repository](https://github.com/SuperiorByteWorks-LLC/agri-data-toolkit/issues).
