# LightBurn Software Workflow

This guide covers the universal steps for preparing files and operating lasers using LightBurn.



## Connecting to a Laser
1. Connect the USB cable from the laptop to the specific laser machine you are using.
2. Open **LightBurn**.
3. In the **Laser** window (bottom right), check the status:
   * **Ready:** You are connected and good to go.
   * **Disconnected:** Ensure the laser is powered on. Select the correct COM port or machine profile from the dropdown menu.
4. **Device Profile:** Ensure the dropdown shows the correct laser model (e.g., Boss, Glowforge, or Custom CO2) to ensure the bed dimensions are correct.

---

## Importing and Scaling
* **Importing:** Use `File > Import` to bring in your design (`.svg`, `.dxf`, `.ai`, `.pdf`).
* **Units:** Toggle between **mm** and **Inches** in the top toolbar. 
* **Placement:** Move your design within the grid. The **Green Dot** on your design indicates the "Job Origin."

---

## Materials Library
Using a library ensures consistent results and prevents damage to the equipment.

1. Open the **Library** tab.
2. Click **Load** if the library for your specific laser isn't visible.
3. Select your material type and thickness.
4. Select the operation (e.g., **Cut**, **Engrave**, or **Score**).
5. With your design selected on the workspace, click **Assign to Selection**.

> **Note:** If a material is not in the library, consult a mentor for recommended Power and Speed settings before manually entering them.

---

## Layers and Settings (Cuts / Layers)
Each color in your design represents a different "Layer" with its own instructions.



* **Speed:** How fast the laser head moves (mm/sec or mm/min).
* **Max Power:** The strength of the beam (%). 
* **Air Assist:** Always ensure this is toggled **ON** for cutting to prevent fires and keep the lens clean.
* **Passes:** For thicker materials, it is often better to do two passes at a lower power than one pass at a very high power.

---

## Job Setup & Execution
Before firing the laser, verify your positioning logic in the **Laser** tab:

1. **Start From:** * **User Origin:** Starts based on where you manually set the head on the machine.
   * **Absolute Coords:** Matches the software grid exactly to the laser bed.
2. **Job Origin:** Set the radio button (usually bottom-left) to tell the laser where to begin calculating the path.
3. **Frame:** **Always run a frame.** Click the "Square" or "Circle" frame button to watch the laser head trace the path. Ensure it does not hit any material weights or the edges of the bed.

---

## Software Troubleshooting

```mermaid
graph TD
    A[LightBurn Issue] --> B{Laser Not Found?}
    B -- Yes --> C[Check USB & Check if correct Device Profile is selected]
    B -- No --> D{Cut Not Deep Enough?}
    D -- Yes --> E[Verify Power/Speed & Check if 'Output' is toggled ON]
    D -- No --> F{Design is Mirror Image?}
    F -- Yes --> G[Check Device Settings - Origin Corner / Front-Left vs Rear-Left]