The `ZoneManager` is a **domain-level utility**, meaning it combines multiple lower-level utilities to provide a higher-level, feature-specific function.

Its purpose is to **dynamically map out key UI zones**, enabling more accurate and efficient detection of color-based objects and image-based sprites across the game screen.

## How it works

1. **Initial Zone Detection (Template Matching)**  
   The `ZoneManager` first runs **template matching** to locate major UI components:
   - **Control panel** (inventory, tabs, etc.)
   - **Mini-map area** (orbs, compass, map)
   - **Chatbox**
   - **Game view** (calculated as the remaining area after excluding the above zones)

2. **Zone Expansion (SubZoneMapper)**  
   After the core regions are located, `ZoneManager` uses the helper class `SubZoneMapper` to define additional sub-zones within each region. These sub-zones are generated using **predefined offsets** relative to the parent zone.

3. **Final Output**  
   The result is a `Map<String, Rectangle>`:
   - The `String` key represents a **named zone**, e.g., `"hpText"`.
   - The `Rectangle` value gives the **exact screen location**, e.g., `new Rectangle(zone.x + 4, zone.y + 55, 20, 13)`.

## The outliers

```java
controller().zones().getGameView()
```
Will return a fresh screenshot of specifically the game view as a `BufferedImage`, which is often not a clean rectangle.
This is easier for template matching, OCR and colour detection.

```java
controller().zones().getInventorySlots()
```
Will return a list of `Rectangles`, with the index of each corresponding to it's location 0-27, left to right then top to bottom.

## Instructions on use:

You will be able to grab zone elements by using the getters in the `ZoneManager` and inputting a specific key.
**Please find these keys inside `SubZoneMapper`.**
Because `ZoneManager` is stateful (dependant on whether the client is fixed or resizable) you must grab it through the controller.

Examples:

```java
Rectangle foo = controller().zones().getInventorySlots("String key");
Rectangle foo = controller().zones().getMinimap("String key");
Rectangle foo = controller().zones().getChatTabs("String key");
Rectangle foo = controller().zones().getCtrlPanel("String key");

BufferedImage foo = controller().zones().getGameView("String key");
```
