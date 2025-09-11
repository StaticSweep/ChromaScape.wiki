ChromaScape requires specific client configurations to ensure optimal performance and reliability. Please follow these requirements carefully before running any scripts.

## Windows Scaling
Windows 10/11 – Set Display Scaling to 100%
* Right-click on your desktop and select Display settings.
* Under Scale and layout, find Change the size of text, apps, and other items.
* From the drop-down menu, select 100%.

## RuneScape Settings UI Layout
You should set your UI to be either "Resizable - Classic" or "Fixed - Classic". "Resizable - Modern" will unfortunately not be supported due to template dependencies.

> You will also have to select either "Fixed" or "Resizable" in the Web UI before starting your script.

## RuneLite Entity Hider Plugin
Purpose: Reduces visual noise and improves detection accuracy by removing unnecessary screen elements.

### Setup Instructions:

1. Navigate to the RuneLite Plugin Hub
2. Install and enable the Entity Hider plugin
3. Configure the plugin to hide non-essential entities such as:
    * Other players (recommended)
    * Unnecessary animations or effects (recommended)
4. Restart RuneLite after configuration

> Note: Hiding relevant entities may cause script failures. Only hide elements that do not interfere with your automation tasks.

## Display Brightness Configuration
Purpose: Ensures consistent colour detection across different lighting conditions and monitors.

### Required Setting:
Set the in-game brightness slider to the middle position (50%)
This standardizes colour values for template matching and HSV detection algorithms

> Important: Deviating from this brightness setting may cause colour-based detection methods to fail or behave inconsistently.

## RuneLite Username Display
Purpose: Takes out your username from the Window Handle (HWND) and allows the program to correctly detect RuneLite.

1. Navigate to RuneLite Settings
2. Locate the "Show display name in title" option
3. Ensure this checkbox is UNCHECKED
4. Apply settings and restart the client

<img width="230" height="409" alt="RSN" src="https://github.com/user-attachments/assets/665a84dc-86eb-472b-9742-6d0862f9569c" />