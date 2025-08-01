### Step 1: Taking a Screenshot

To take a screenshot:

1. Open the ChromaScape desktop UI.
2. Open your OSRS client.
3. Activate the `Screenshotter.java` script.

> **Note:**  
> The script will exit early from the `cycle()` loop, so the duration does **not** matter.  
> However, make sure to select the correct UI mode—**Fixed** or **Resizable**—as required.

Once the script completes, a temporary screenshot will be saved to the `output/` directory as `original.png`.  
You **do not** need to modify this file.

---

### Step 2: Using the Sliders

In the web UI:

1. Click the **Colour Picker** button in the top-right corner.
2. Adjust the HSV sliders to isolate your desired colour.
3. Give your colour a name and submit it.

Once submitted, your named colour is now usable.  
Refer to the [Making Your First Script](./Making-Your-First-Script) wiki page for an example of how to use it in your automation code.
