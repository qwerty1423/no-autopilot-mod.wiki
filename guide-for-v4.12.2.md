im lazy so... here's an llm generated how to use guide???
edited it a bit though

# up to date for v4.12.2

**NOAutopilotMod** is a BepInEx plugin for *Nuclear Option* that adds an Autopilot, Auto-GCAS, and Auto-Jammer to the game. It has a GUI for setting values and a HUD overlay for system status.

## Installation

1. Install BepInEx.
2. (Recommended) Install BepInEx Configuration Manager.
3. Download  `NOAutopilotMod.zip` and extract the dll.
4. Place the dll into your `BepInEx/plugins/` folder.
5. Run the game once to generate the config file.

## Default Controls

| Action | Default Key | Description |
| :--- | :---: | :--- |
| **Open Menu** | `F8` | Toggles the draggable configuration window. |
| **Toggle Autopilot** | `=` (Equals) | Master switch for AP engagement. |
| **Toggle Auto-GCAS** | `\` (Backslash) | Enables/Disables Ground Collision Avoidance. |
| **Toggle Auto-Jammer** | `/` (Slash) | Enables/Disables automatic jamming based on energy. |
| **Altitude +** | `Up Arrow` | Small altitude increase (+0.1m). |
| **Altitude -** | `Down Arrow` | Small altitude decrease (-0.1m). |
| **Altitude ++** | `Left Arrow` | Large altitude increase (+100m). |
| **Altitude --** | `Right Arrow` | Large altitude decrease (-100m). |
| **Climb Rate +** | `Page Up` | Increases max allowed vertical speed. |
| **Climb Rate -** | `Page Down` | Decreases max allowed vertical speed. |
| **Bank Left** | `[` | Adjusts Target Roll or Target Course Left. |
| **Bank Right** | `]` | Adjusts Target Roll or Target Course Right. |
| **Bank Reset** | `'` (Quote) | Levels wings / clears Course hold if it's set. (you might need to hold it down) |
| **Speed Hold** | `;` (Semicolon) | Locks current speed or disengages speed hold. |

***

# UI

Press `F8` to open the control window. The window is draggable and resizable. There are also tooltips if you hover over buttons.

### Input Fields & Buttons
The menu displays current flight data (Altitude, VS, Roll, Speed, Course) on the left.

*   **Text Boxes:** You can type precise values into the text boxes (e.g., "5000" for altitude).
    *   **Note:** Typing a value does **not** apply it immediately. You must click **Set Values** to push the text box data to the autopilot controller.
    *   **CLR (Clear):** Disables that specific hold mode (e.g., clicking CLR next to Altitude will stop the AP from controlling pitch/altitude, but it may still control roll if that is set).
    *   **RST (Reset):** Resets a value (specifically for Climb Rate) to the config default.

### Throttle Limiter (AB0/AB1)
Next to the Speed row, there is a button labeled **AB0** or **AB1**.
*   **AB0 (Default):** The throttle is limited to safe ranges. It will not use Afterburner and will not use Airbrakes (0% throttle).
*   **AB1:** Extreme mode. The AP is allowed to use full Afterburner and 0% throttle (Airbrake range) to catch up to the target speed.

***

# Features Breakdown

### 1. Altitude & Vertical Speed
The AP uses a PID controller to maintain altitude.
*   **Climb Rate:** This acts as a "speed limit" for your vertical movement. If you are at 100m and request 5000m, the plane will pitch up until it hits the `Max Vertical Speed` (default 40m/s), hold that climb, and then level off at 5000m.
*   **Safety Floor:** The mod has a minimum target altitude (Default 20m) for the large down key to help prevent you from crashing.

### 2. Speed Hold
Calculates required throttle to maintain a specific airspeed.
*   **Pitch Compensation:** The auto-throttle attempts to account for pitching up requiring more throttle.
*   **Auto-Throttle:** Currently does not support mach hold, only airspeed hold.

### 3. Heading & Roll
The mod has two modes for lateral control, determined by which value is set:
1.  **Roll Hold:** Keeps the wings tilted at a specific angle. Useful for long orbiting turns.
2.  **Course Hold:** Steers the plane to a specific compass heading (0-360).
    *   *Priority:* If a Course is set, Roll Hold is ignored. The AP will bank the plane up to the "Course Roll Limit" (Default 45°) to intercept the heading.

### 4. Auto-GCAS (Ground Collision Avoidance System)
Always active (unless toggled via `\`).
*   Displays "PULL UP" on the HUD overlay if terrain impact is predicted.
*   If impact is imminent, the system takes control, rolls wings level, and pulls 5G to avoid the ground.
*   Once clear, it returns control to the pilot (or the previous AP state).

### 5. Auto-Jammer
Activate with `/` key.
*   Checks for Jamming Pods on your aircraft, and the presence of more than 0 selected targets.
*   Automatically fires the jammer based on the aircraft's energy supply (battery).
*   **Logic:** Fires when energy > 99%, rests to recharge, then fires again. Includes randomization options in the config to mimic human behavior.

### 6. HUD Overlay
A text overlay appears on the left side of your HUD (near the fuel gauge).
*   **Fuel Info:** Adds estimated flight time remaining and range based on current fuel flow.
*   **AP Status:** Shows target Altitude, Speed, and Heading when AP is engaged.
*   **GCAS Status:** Shows "GCAS OFF", "A-GCAS" (Active), or "PULL UP".

***

# Issues & Workarounds

### Speed Hold Overshoot on Engage
When engaging Speed Hold while at a throttle setting significantly different from what is needed, the PID controller may "wind up" or reset incorrectly, causing a momentary dip to 0% throttle or a spike to 100% before stabilizing.

just ignore it, it doesn't really affect anything.

### Roll limit when course hold is set
If you have a Course set (e.g., heading 180) and you try to use the bracket keys `[` `]` to adjust your bank angle, the AP will interpret this as changing your *Course*, not your bank.

if you want to change the roll limit, you will have to use the GUI.

### Overlay issues
The text overlay is positioned relative to the Fuel Gauge. On certain aircraft or custom resolutions, this text may overlap with existing HUD elements.
If this happens, either use the bepinex config manager to change the `Stack Start X` and `Stack Start Y` options if you have it installed, or you can edit the `com.qwerty1423.noautopilotmod.cfg` file.