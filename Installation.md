# Installation

Follow these steps to install and configure UltimaPy.

## Installation via pip
```bash
pip install ultimapy
```

## Configuration

UltimaPy requires the path to your Ultima Online client files. Configure this using one of the following methods:

### Method 1: Environment File
Create a file named `environment.ini` in your project directory with the following content:
```ini
ULTIMA_FILES_DIR=/path/to/ultima
```

### Method 2: Django Settings
Add this line to your Django `settings.py`:
```python
ULTIMA_FILES_DIR = '/path/to/ultima'
```

### Method 3: Environment Variable
Set the `ULTIMA_FILES_DIR` variable in your system environment:
```bash
export ULTIMA_FILES_DIR=/path/to/ultima
```

For more details, see [Usage Examples](Usage-Examples).
