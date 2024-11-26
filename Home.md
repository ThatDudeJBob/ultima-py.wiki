# UltimaPy Wiki: Comprehensive Guide

Welcome to the UltimaPy Wiki! This guide provides a complete overview of using UltimaPy, a Python library for extracting and rendering assets from Ultima Online client files.

---

## Table of Contents

1. [Introduction](#introduction)
2. [Installation](#installation)
3. [Configuration](#configuration)
4. [Getting Started](#getting-started)
5. [SDK Modules](#sdk-modules)
> * [Art Module](#art-module)
> * [Animations Module](#animations-module)
> * [Gumps Module](#gumps-module)
> * [Hues Module](#hues-module)
> * [Fonts Module](#fonts-module)
> * [Skills Module](#skills-module)
6. [Advanced Features](#advanced-features)
7. [Contributing](#contributing)
8. [License](#license)


---

## Introduction

UltimaPy is a Python library for rendering and extracting assets from Ultima Online client files. It provides tools to access items, terrain, animations, and other data directly from the client files, making it ideal for projects like custom server tools, map editors, or web applications.

### Key Features
- Rendering static items, terrain, animations, and gumps.
- Extracting and managing skill data.
- Applying hues and rendering text with in-game fonts.
- Cross-platform compatibility (Linux, macOS, Windows).

UltimaPy is inspired by the Ultima SDK and adapted for Python, offering a modern, flexible solution for developers.

---

## Installation

Install UltimaPy using pip:

'''
pip install ultimapy
'''

Ensure you have Python 3.7 or higher installed. For more information, visit the [Python Downloads](https://www.python.org/downloads/) page.

---

## Configuration

UltimaPy requires you to specify the location of your Ultima Online client files. You can configure this in one of three ways:

### Environment File
Create an `environment.ini` file and add:
'''
ULTIMA_FILES_DIR=/path/to/ultima
'''

### Django Settings
Add the following to your Django `settings.py`:
'''
ULTIMA_FILES_DIR = '/path/to/ultima'
'''

### Environment Variable
Set the `ULTIMA_FILES_DIR` environment variable:
'''
export ULTIMA_FILES_DIR=/path/to/ultima
'''

---

## Getting Started

Here's how to use UltimaPy to render a static item and apply a hue.

### Render a Static Item
'''
from ultimapy.sdk.art import Art

item_id = 0x0F6C  # Moongate
item_image = Art.get_static(item_id)
item_image.save("moongate.png")
'''

### Apply a Hue
'''
from ultimapy.sdk.hues import Hues

hue = Hues.HUES[32]  # Red
hued_image = hue.apply_to(item_image)
hued_image.save("hued_moongate.png")
'''

---

## SDK Modules

UltimaPy provides a range of modules to access and render Ultima Online client data. This section outlines all available modules, their functionality, and example usage.

### Art Module
#### Key Method
- **`Art.get_static(item_id, check_max_id=True)`**
  '''
  Parameters:
  - item_id: ID of the static item to render.
  - check_max_id: Validate item ID (default: True).
  Returns: Pillow.Image object.
  '''

#### Example Usage
'''
from ultimapy.sdk.art import Art

item_id = 0x0F6C  # Moongate
image = Art.get_static(item_id)
image.save("moongate.png")
'''

---

### Animations Module
#### Key Method
- **`Animation.get_animation(body, action, direction, hue=0, first_frame=False)`**
  '''
  Parameters:
  - body: Body ID of the entity.
  - action: Animation action (e.g., standing).
  - direction: Facing direction (0-7).
  - hue: Hue ID to apply (default: 0).
  - first_frame: Only retrieve the first frame (default: False).
  Returns: List of ImageFrame objects.
  '''

#### Example Usage
'''
from ultimapy.animations import Animation

frames = Animation.get_animation(400, 0, 1, 32)
frames[0].bitmap.save("first_frame.png")
'''

---

### Gumps Module
#### Key Method
- **`Gumps.get_gump(gump_id)`**
  ```
  Parameters:
  - gump_id: ID of the gump to render.
  Returns: Pillow.Image o# UltimaPy Wiki: Comprehensive Guide

Welcome to the UltimaPy Wiki! This guide provides a complete overview of using UltimaPy, a Python library for extracting and rendering assets from Ultima Online client files.

---

## Table of Contents

1. [Introduction](#introduction)
2. [Installation](#installation)
3. [Configuration](#configuration)
4. [Getting Started](#getting-started)
5. [SDK Modules](#sdk-modules)
> * [Art Module](#art-module)
> * [Animations Module](#animations-module)
> * [Gumps Module](#gumps-module)
> * [Hues Module](#hues-module)
> * [Fonts Module](#fonts-module)
> * [Skills Module](#skills-module)
6. [Advanced Features](#advanced-features)
7. [Contributing](#contributing)
8. [License](#license)


---

## Introduction

UltimaPy is a Python library for rendering and extracting assets from Ultima Online client files. It provides tools to access items, terrain, animations, and other data directly from the client files, making it ideal for projects like custom server tools, map editors, or web applications.

### Key Features
- Rendering static items, terrain, animations, and gumps.
- Extracting and managing skill data.
- Applying hues and rendering text with in-game fonts.
- Cross-platform compatibility (Linux, macOS, Windows).

UltimaPy is inspired by the Ultima SDK and adapted for Python, offering a modern, flexible solution for developers.

---

## Installation

Install UltimaPy using pip:

'''
pip install ultimapy
'''

Ensure you have Python 3.7 or higher installed. For more information, visit the [Python Downloads](https://www.python.org/downloads/) page.

---

## Configuration

UltimaPy requires you to specify the location of your Ultima Online client files. You can configure this in one of three ways:

### Environment File
Create an `environment.ini` file and add:
'''
ULTIMA_FILES_DIR=/path/to/ultima
'''

### Django Settings
Add the following to your Django `settings.py`:
'''
ULTIMA_FILES_DIR = '/path/to/ultima'
'''

### Environment Variable
Set the `ULTIMA_FILES_DIR` environment variable:
'''
export ULTIMA_FILES_DIR=/path/to/ultima
'''

---

## Getting Started

Here's how to use UltimaPy to render a static item and apply a hue.

### Render a Static Item
'''
from ultimapy.sdk.art import Art

item_id = 0x0F6C  # Moongate
item_image = Art.get_static(item_id)
item_image.save("moongate.png")
'''

### Apply a Hue
'''
from ultimapy.sdk.hues import Hues

hue = Hues.HUES[32]  # Red
hued_image = hue.apply_to(item_image)
hued_image.save("hued_moongate.png")
'''

---

## SDK Modules

UltimaPy provides a range of modules to access and render Ultima Online client data. This section outlines all available modules, their functionality, and example usage.

### Art Module
#### Key Method
- **`Art.get_static(item_id, check_max_id=True)`**
  '''
  Parameters:
  - item_id: ID of the static item to render.
  - check_max_id: Validate item ID (default: True).
  Returns: Pillow.Image object.
  '''

#### Example Usage
'''
from ultimapy.sdk.art import Art

item_id = 0x0F6C  # Moongate
image = Art.get_static(item_id)
image.save("moongate.png")
'''

---

### Animations Module
#### Key Method
- **`Animation.get_animation(body, action, direction, hue=0, first_frame=False)`**
  '''
  Parameters:
  - body: Body ID of the entity.
  - action: Animation action (e.g., standing).
  - direction: Facing direction (0-7).
  - hue: Hue ID to apply (default: 0).
  - first_frame: Only retrieve the first frame (default: False).
  Returns: List of ImageFrame objects.
  '''

#### Example Usage
'''
from ultimapy.animations import Animation

frames = Animation.get_animation(400, 0, 1, 32)
frames[0].bitmap.save("first_frame.png")
'''

---

### Gumps Module
#### Key Method
- **`Gumps.get_gump(gump_id)`**
  ```
  Parameters:
  - gump_id: ID of the gump to render.
  Returns: Pillow.Image object.
  ```

#### Example Usage
```
from ultimapy.sdk.gumps import Gumps

gump_id = 0x090A  # Backpack gump
gump_image = Gumps.get_gump(gump_id)
gump_image.save("backpack.png")
```

---

### Hues Module
#### Key Method
- **`Hues.apply_to(image, only_grey_pixels=False)`**
  ```
  Parameters:
  - image: The base Pillow.Image to hue.
  - only_grey_pixels: Apply hues only to grey-scale pixels (default: False).
  Returns: A new Pillow.Image object with the hue applied.
  ```

#### Example Usage
```
from ultimapy.sdk.hues import Hues
from ultimapy.sdk.art import Art

item_id = 0x0F6C  # Moongate
hue_id = 32       # Red hue

base_image = Art.get_static(item_id)
hue = Hues.HUES[hue_id]
hued_image = hue.apply_to(base_image)
hued_image.save("hued_moongate.png")
```

---

### Fonts Module
#### Key Method
- **`ASCIIFont.get_string_image(text)`**
  ```
  Parameters:
  - text: The string to render.
  Returns: Pillow.Image object containing the rendered text.
  ```

#### Example Usage
```
from ultimapy.ascii_font import ASCIIFont

font = ASCIIFont.FONTS[3]  # Select a font
text_image = font.get_string_image("Hello, Sosaria!")
text_image.save("greeting.png")
```
---

### Skills Module
#### Key Methods
1. **`Skills.get_skill_by_id(skill_id)`**
   ```
   Parameters:
   - skill_id: The ID of the skill.
   Returns: A Skill object containing skill details.
   ```

2. **`Skills.get_all_skills()`**
   ```
   Returns: A list of Skill objects for all available skills.
   ```

#### Example Usage
```
from ultimapy.skills import Skills

# Retrieve all skills
all_skills = Skills.get_all_skills()

# Print skill names
for skill in all_skills:
    print(f"ID: {skill.index}, Name: {skill.name}")
```

---

## Advanced Features

UltimaPy supports the following advanced capabilities:
1. Multi-tile Rendering: Combine multiple tiles into a single image.
2. Map Rendering: Render specific areas of the map.
3. Overlays: Layer multiple images or hues.

---

## Contributing

We welcome contributions! Follow these steps:

1. Fork the repository.
2. Create a new branch:
   ```
   git checkout -b feature-branch
   ```
3. Commit your changes:
   ```
   git commit -m "Description of changes"
   ```
4. Push and create a pull request.

Feel free to ask questions in the [Issues](https://github.com/jackuoll/ultima-py/issues) section.

---

## License

UltimaPy is licensed under the MIT License. See the [LICENSE](https://github.com/jackuoll/ultima-py/blob/main/LICENSE) file for details.bject.
  ```

#### Example Usage
```
from ultimapy.sdk.gumps import Gumps

gump_id = 0x090A  # Backpack gump
gump_image = Gumps.get_gump(gump_id)
gump_image.save("backpack.png")
```

---

### Hues Module
#### Key Method
- **`Hues.apply_to(image, only_grey_pixels=False)`**
  ```
  Parameters:
  - image: The base Pillow.Image to hue.
  - only_grey_pixels: Apply hues only to grey-scale pixels (default: False).
  Returns: A new Pillow.Image object with the hue applied.
  ```

#### Example Usage
```
from ultimapy.sdk.hues import Hues
from ultimapy.sdk.art import Art

item_id = 0x0F6C  # Moongate
hue_id = 32       # Red hue

base_image = Art.get_static(item_id)
hue = Hues.HUES[hue_id]
hued_image = hue.apply_to(base_image)
hued_image.save("hued_moongate.png")
```

---

### Fonts Module
#### Key Method
- **`ASCIIFont.get_string_image(text)`**
  ```
  Parameters:
  - text: The string to render.
  Returns: Pillow.Image object containing the rendered text.
  ```

#### Example Usage
```
from ultimapy.ascii_font import ASCIIFont

font = ASCIIFont.FONTS[3]  # Select a font
text_image = font.get_string_image("Hello, Sosaria!")
text_image.save("greeting.png")
```
---

### Skills Module
#### Key Methods
1. **`Skills.get_skill_by_id(skill_id)`**
   ```
   Parameters:
   - skill_id: The ID of the skill.
   Returns: A Skill object containing skill details.
   ```

2. **`Skills.get_all_skills()`**
   ```
   Returns: A list of Skill objects for all available skills.
   ```

#### Example Usage
```
from ultimapy.skills import Skills

# Retrieve all skills
all_skills = Skills.get_all_skills()

# Print skill names
for skill in all_skills:
    print(f"ID: {skill.index}, Name: {skill.name}")
```

---

## Advanced Features

UltimaPy supports the following advanced capabilities:
1. Multi-tile Rendering: Combine multiple tiles into a single image.
2. Map Rendering: Render specific areas of the map.
3. Overlays: Layer multiple images or hues.

---

## Contributing

We welcome contributions! Follow these steps:

1. Fork the repository.
2. Create a new branch:
   ```
   git checkout -b feature-branch
   ```
3. Commit your changes:
   ```
   git commit -m "Description of changes"
   ```
4. Push and create a pull request.

Feel free to ask questions in the [Issues](https://github.com/jackuoll/ultima-py/issues) section.

---

## License

UltimaPy is licensed under the MIT License. See the [LICENSE](https://github.com/jackuoll/ultima-py/blob/main/LICENSE) file for details.
