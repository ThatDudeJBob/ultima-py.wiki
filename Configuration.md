# Configuration

UltimaPy requires you to specify the location of your Ultima Online client files. You can configure this in one of three ways:

1. **Environment File**:
   Create an `environment.ini` file and add:
   ```
   ULTIMA_FILES_DIR=/path/to/ultima
   ```

2. **Django Settings**:
   Add the following to your Django `settings.py`:
   ```
   ULTIMA_FILES_DIR = '/path/to/ultima'
   ```

3. **Environment Variable**:
   Set the `ULTIMA_FILES_DIR` environment variable:
   ```
   export ULTIMA_FILES_DIR=/path/to/ultima
   ```
