# Getting Started

Here's how to use UltimaPy to render a static item and apply a hue.

1. **Render a Static Item**:
   ```
   from ultimapy.sdk.art import Art

   item_id = 0x0F6C  # Moongate
   item_image = Art.get_static(item_id)
   item_image.save("moongate.png")
   ```

2. **Apply a Hue**:
   ```
   from ultimapy.sdk.hues import Hues

   hue = Hues.HUES[32]  # Red
   hued_image = hue.apply_to(item_image)
   hued_image.save("hued_moongate.png")
   ```
