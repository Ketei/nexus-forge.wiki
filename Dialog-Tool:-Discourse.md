### I. Introduction to Discourse

#### 1.1 Purpose: Dynamic and Context-Aware Dialogue

The **Discourse** tool (Singleton: `NexusForge.Discourse`, Class: `DialogParser`) is the dedicated component within Nexus Forge for creating, organizing, and managing all your game's dialogue and conversational flow.

The primary purpose of Discourse is to produce conversations that are as **dynamic and context-aware as possible**. By leveraging built-in logic nodes, you can design a single dialogue path that automatically adapts to the game state—for instance, changing a single line of text if a player has completed a specific quest, without needing to duplicate or create entirely separate conversation files.

#### 1.2 Design Philosophy

* **Efficiency:**: Discourse features tools to make creating and editing conversations easy.
* **Clarity:**: The tool has icon and color identifiers to try and make its use as straightforward as possible.
* **Flexibility:** Discourse will only output simple data types through its signals; This decoupled approach ensures that you have complete freedom to design your GUI, use any Godot nodes, and handle any performance constraints without being locked into a rigid scene or UI template.

#### 1.3 Storage and Convenience

Every conversation created using the Discourse tool is stored as an individual **Resource (.tres)** file of class `EditorDiscourseDialog`.

* **Resource Management:** The file features a custom icon, allowing for easy identification and organization of the files within your project file system.
* **Editor Integration:** The plugin automatically opens a conversation file in the Discourse editor when you **double-click** the `.tres` resource in the Godot FileSystem dock.

---

### II. The GraphEdit Interface

The Discourse tool is centered around a custom editor interface, divided into three main areas designed to maximize efficiency in dialogue creation, organization, and localization.

#### 2.1 Side Panels (Files and Nodes)

##### A. Top-Left: Conversations (File Management)

This panel manages all open conversation files:

* **File Display:** Displays the file name of each open conversation without the path or extension.
* **Tooltip:** Hovering over a file name reveals the full path to the open resource (`.tres`).
* **Switching:** Single-clicking a file name instantly switches the main editor window to that conversation.

##### B. Bottom-Left: Nodes (Organization and Navigation)

This panel provides a hierarchical view of all nodes within the current conversation:

* **Node Listing:** Shows all nodes added to the conversation, functioning similarly to Godot’s Scene Tree dock.
* **Navigation:** Double-clicking a node name in this list will automatically scroll the main GraphEdit window to center on that node.
* **Organization:** You can create folders within this panel and drag nodes into them. These folders are purely for **organizational purposes** and do not affect the conversation's logic or final output.
* **Renaming/ID:** Nodes can be renamed via the adjacent pencil icon. **The name of the node serves as its unique user-given ID** for programmatic access (e.g., starting a conversation at a specific point).
> [!NOTE]
> When exporting not all editor nodes will included in the release build, so not all IDs will be available in the final game.


#### 2.2 Main Window (GraphEdit and Menu Bar)

The central area is split between the GraphEdit canvas and the primary menu bar.

##### A. Top Menu Bar (Control and Creation)

* **Discourse Dropdown:** Contains file management and utility actions:
    * Create New, Save Current, Open Dialog, Close Current Dialog.
    * **Check for Issues:** Runs basic validation checks on the current conversation. When activated, a dedicated issues window opens at the bottom of the editor (similar to Godot’s output panel). Each issue displayed can be dismissed by clicking the adjacent **X** icon, and **double-clicking an issue will automatically scroll the GraphEdit canvas to center the problematic node.**
    * **Set File Locale Group:** Defines an ID (e.g., `TownConversation`) for the conversation file. **This feature is key for export optimization.** Any conversation files assigned the same ID will have their localization data merged into a single file resource during export. This prevents individual conversations from causing performance hiccups by requiring many small text loads, allowing developers to manage a single, large background load (e.g., all town dialogues) instead.
    * **Settings:** Options to change the Discourse **Default Language**.
* **Create Dropdown:** This is the primary point for adding new nodes, categorized by function (e.g., Logic, Dialogue, Events).
* **Quick Buttons:** Includes dedicated buttons for **Save Dialog** and **Open Dialog**.
* **GraphEdit Buttons:** Several standard GraphEdit controls are placed here to keep the canvas clutter-free.

##### B. Localization Controls (Top Right)

* **Current Localization Dropdown:** Allows you to quickly switch the language being *displayed* in all localizable nodes on the GraphEdit. This lets you work on translations without leaving the graph view.
* **Localization Window Button:** Toggles the editor to the specialized **Localization Window** for bulk editing and detailed translation work.

#### 2.3 The Localization Window

This specialized interface is designed for efficient localization and phrase management, replacing the GraphEdit view temporarily.

##### A. Locales and Node Selection (Left Panels)

* **Top-Left (Locales):** Lists all active locales for the conversation. Double-clicking a locale switches the **Localization Window** view to that language. The currently active language is displayed below (e.g., "Current locale: United States of America's English").
* **Bottom-Left (Localizable Nodes):** Lists every node in the conversation that contains localizable text. Double-clicking a node here loads it into the central editor panel for translation in the currently selected locale.

##### B. The Localization Editor (Center)

The layout of the center area changes based on the node type being edited:

| Node Type | Editor View |
| :--- | :--- |
| **Text** | Displays the **Original Text** (in the default language) above, and the editable field for the **Selected Language Text** below. |
| **Options** | A three-column table showing the Choice Index, the **Default Language Text**, and the editable field for the **Selected Language Text**. |

##### C. Format Phrase Section (Right)

This panel is where global, reusable format keys are defined, accessible in dialogue via the `{&KEY}` syntax.

1.  **Creation:** Use the "Dialog Bubble and Green +" icon to define a new key (e.g., `GREETING`) and its default text (e.g., `"Hello {$player/name}"`).
2.  **Case Editing:** Click the pencil icon next to the phrase text to enter the advanced **Case Definition** view.
3.  **Case Definition View:**
    * **Top:** Displays the key being edited (`GREETING`) and a save button to exit.
    * **Dropdown:** Defines the format field you are creating cases for (e.g., `{$player/name}`).
    * **Default Case:** The text used when none of the custom cases match the provided data.
    * **Custom Cases:** Define specific matches (left field) and the replacement text (right field).
    * **Advanced Use:** Case text can utilize **other format keys** (e.g., `{$player/name} level {$player/level}`), allowing sophisticated, nested string substitution and context passing.
4.  **Returning:** Use the **"<" symbol** button (top right of the Localization Window) to return to the main GraphEdit view.

#### 2.4 The GraphEdit Canvas

The canvas uses standard GraphEdit functionality with several key workflow enhancements:

* **Connections and Ports (Visual Cues):** Each node input and output port is designed for maximum clarity:
    * **Flow Ports:** The main conversational flow is indicated by **Green** connectors, which feature a **triangle pointing right** to signify the directional progression of the dialogue.
    * **Data Ports:** All other data ports are **color-coded** based on the data type (e.g., string, integer, boolean) and include a **small icon** representing the expected data type. This helps ensure quick, accurate connections.
* **Quick Connection Spawning:** When dragging a connection cable from an output port, hold **Ctrl** and release the mouse button (connecting to nothing) to open a popup menu. Selecting a compatible node type here will instantly spawn the new node and connect it.
* **Frames (Node Groups):** Frames can be created via the **Create** menu and act as visual groups. Moving a frame moves all nodes inside it, and frames automatically resize.
    * Controls: Buttons for changing the frame's tint and removing the frame.
    * Title: Double-clicking the top-center area of the frame allows for a custom title.
* **Duplication and Copy/Paste:**
    * **Copying/Duplicating** a node preserves its connections to other copied/duplicated nodes.
    * Nodes duplicated from within a frame will spawn **inside** the same frame, which will resize automatically.
    * **Spawning Location:** Pasted or newly created nodes appear at the **center** of the GraphEdit. Duplicated nodes appear slightly **below and to the right** of their originals.

---

### III. Core Dialogue and Setup Nodes

These nodes are the fundamental building blocks for text display, player choice, and conversation setup.

#### Node Header Controls

All nodes feature common controls in their header:

| Icon | Function | Description |
| :--- | :--- | :--- |
| **X** | **Remove Node** | Deletes the node from the conversation graph. |
| **Duplicate** | **Duplicate Node** | Creates an exact copy of the node, preserving internal settings and spawning it near the original. |
| **Locale Button** | **Enable Localization** | (On **Dialog** and **Localized Text** nodes only) Marks the node as translatable, making it appear in the Localization Window. |

> [!NOTE]
> To remove the localization property use the Localization Window, locate the node in the appropriate tree (**Dialog**, **Options**, or **Text**), and click the trash bin icon.

#### Node Descriptions

##### 1. Entry Node

* **Purpose:** The single required node that defines the starting point of the conversation flow.
* **Connections:** Single output flow port.

##### 2. Dialog Node

* **Purpose:** The primary node for displaying dialogue text to the player.
* **Output:** Generates the raw string data and signals for the user's GUI to display.
* **Key Fields:**
    * **Dialog Box:** The text field where you write the dialogue. It supports advanced string formatting (variable access, method calls, and phrase formats).
    * **Character ID:** A string field for the ID of the character speaking (to be interpreted by the user's game logic).
    * **Persistence Checkbox:** A boolean flag to signal that the user's GUI should keep the dialogue box visible until a subsequent dialogue appears or the conversation ends.
* **Inputs:**
    * **Flow Input:** Connects the previous node in the flow.
    * **Character Input (Settings):** Connects to a **Character Setting Node**.
    * **Dialog Input (Settings):** Connects to a **Dialog Setting Node**.
    * **Dialog Input (String Data):** Allows connecting another data node (e.g., **Localized Text** or a **Conditional Value**) to supply fully dynamic text at runtime, enabling context-aware conversation lines.
* **Dialog End:** When the flow exits a Dialog node without connecting to another node, it is considered a "Dialog End" event.

##### 3. Choices Node

* **Purpose:** Presents the player with multiple selection options, branching the conversation flow.
* **Settings:** Features a **Spinbox** to set the number of choices (1, 2, 3, etc.).
* **Connections:**
    * **Flow Input:** Connects the previous node in the flow.
    * **Outputs:** Generates an individual flow output for *each* choice defined.
    * **Inputs (Settings):** Generates an input port for *each* choice to connect an **Option Setting Node**, controlling its availability.

##### 4. End Node

* **Purpose:** A visual utility node to clearly mark the conclusion of a specific dialogue branch.
* **Functionality:** **Does not perform any functional action** beyond serving as a visual indicator.

---

### IV. Settings Nodes (Controlling Display and Choice Logic)

These nodes configure the parameters for Dialogue and Choice nodes.

##### 1. Dialog Setting Node

* **Purpose:** Provides display customization data for the connected **Dialog Node**.
* **Inputs:**
    * **Font Resource:** Input for a Godot Font Resource.
    * **Scene Resource:** Input for a custom scene (e.g., a specific dialogue box template).
    * **Text Speed Resource:** Input for a resource defining text display speed or behavior.
* **Note:** Discourse does not implement the GUI, so it is the user's responsibility to parse and utilize the data provided by these inputs.

##### 2. Character Setting Node

* **Purpose:** Provides supplemental character display information for the connected **Dialog Node**.
* **Key Fields:**
    * **Display Name:** A string field for the name to display on the dialogue box.
    * **Portrait ID:** A string field for the ID corresponding to the character's portrait asset.
* **Note:** This data must be parsed and used by the user's game logic.

##### 3. Option Setting Node (Crucial for Logic)

* **Purpose:** Defines the runtime conditions for an individual choice option on a **Choices Node**. **This node *does* affect the final data output.**
* **Inputs (Boolean/String Data):**
    * **Show:** Boolean input to define if a choice is included in the output options array. **Default is `true`.** If no connection is made, the option is shown.
    * **Unlocked:** Boolean input to define if a choice is available for selection. **Default is `true`.**
    * **Locked Hint:** String input for text to be displayed if the option is available but locked (e.g., behind a skill requirement). **Default is an empty string (`""`).**
* **Note:** The settings nodes are designed to allow the user to only connect inputs when they need to override the default behavior.

---

### V. Logic and Flow Control Nodes

These nodes allow you to direct the flow of conversation based on data, handle organization, and execute runtime events.

#### 1. Dialog Branch

* **Purpose:** Splits the conversation flow based on a simple true/false condition.
* **Inputs:**
    * **Flow Input:** Connects the previous node in the flow.
    * **Result (Boolean):** The boolean data input (often connected to a **Comparation** or **Variable** node) that determines the output path.
* **Outputs:**
    * **Flow Output (True):** The path the conversation takes if the result is `true`.
    * **Flow Output (False):** The path the conversation takes if the result is `false`.

#### 2. Match

* **Purpose:** A multi-path branching node similar to a switch statement, designed to work efficiently with discrete integer, float, or string values.
* **Settings:** The expected data type (Int, Float, or String) can be toggled by clicking the type icon.
* **Inputs:**
    * **Flow Input:** Connects the previous node in the flow.
    * **Value Input:** The data input (of the configured type) to be matched against the defined cases.
* **Outputs:**
    * **Case Outputs:** A flow output port for each defined case value.
    * **Default Output:** A flow output port for when the input value does not match any of the defined cases.

#### 3. Dialog Merge

* **Purpose:** Takes multiple incoming dialogue flow paths and funnels them into a single, cohesive output path.
* **Inputs (Dynamic):** This node begins with a single input port. A new input port is automatically generated (spawned) whenever you create a connection to the last available port.
    * **Port Management:** To keep the node clean, if you disconnect the **second-to-last** empty input port, the **last** empty port will automatically despawn. The node is designed so there is always, at most, **one** empty input port available at the end. Disconnecting ports that are not the second-to-last one does not trigger a despawn.
* **Output:** Single flow output to continue the conversation.

#### 4. Random Select

* **Purpose:** Selects one of its output dialogue paths at random, allowing for variable conversations without changing game state.
* **Settings:**
    * **Spinbox:** Sets the total number of selectable paths.
    * **Weight Input:** Each output path has an optional integer input port to connect a data node (like a **Value** node) and override the default weight of `1`.
* **Display:** If weights are explicitly set via connected **Value** nodes, the node visually displays the **percentage chance** of selection for each path. If a weight cannot be extracted, it displays `??%`.
* **Outputs:** Multiple flow outputs, one for each option defined in the spinbox.

#### 5. Pause

* **Purpose:** Stops the dialogue flow logic immediately.
* **Functionality:** Emits the internal `dialog_paused` signal, giving the user's game logic an explicit moment to halt conversation progress (e.g., for camera movement or scene transition).

#### 6. Go to Anchor / Anchor

These nodes are purely for visual organization and are not included in the exported dialogue file. They function as graph shortcuts to reduce long, messy connection lines.

* **Anchor Node:**
    * **Purpose:** Serves as a destination point for a **Go to Anchor** node.
    * **Settings:** Contains a text field to define a unique string ID. The ID updates when you click outside the field.
    * **Output:** Single flow output.
* **Go to Anchor Node:**
    * **Purpose:** Acts as a visual shortcut to redirect the flow to a named **Anchor** node elsewhere in the graph.
    * **Settings:** Features a dropdown list populated with the IDs of all available **Anchor** nodes in the current conversation.
    * **Input:** Single flow input.

#### 7. Event

* **Purpose:** Executes non-dialogue related actions that affect the game state, call code, or emit signals when reached in the conversation flow.
* **Inputs:**
    * **Flow Input:** Connects the previous node in the flow.
    * **Set Variable Input (Data):** When data is connected, a text field appears to define a path (e.g., `player/quests_completed`) to set that variable on the `NexusForge.Blackboard` singleton.
    * **Call Method Input (Method Node):** Connects to a **Call Method Node** to execute a specified function.
    * **Emit Signal Input (Signal Node):** Connects to a **Signal Node** to emit a specified signal.
* **Execution Order:** If multiple events are connected, they are executed in a fixed order: **1. Set Variable** → **2. Call Method** → **3. Emit Signal**.
* **Note:** The **Call Method** port is designed for synchronous method calls. **It is NOT designed for asynchronous (`async`) functions; the dialogue flow will not wait for its completion before proceeding.**
* **Output:** Single flow output to continue the conversation.

---

### VI. Data and Utility Nodes

These nodes are used primarily to access, modify, generate, and condition the data that feeds the logic and text generation in the conversation graph.

#### A. Data Access and Generation

| Node Name | Purpose & Configuration | Connections & Functionality |
| :--- | :--- | :--- |
| **Value** | Represents a static, immediate data value. | **Output:** Single data output port. |
| | **Type Configuration:** Data type (Int, Float, Bool, String) can be toggled by clicking the type icon. | **Functionality:** Provides a hardcoded value to connected nodes. |
| **Variable** | Retrieves a dynamic variable from global storage. | **Input:** Text field to input the variable path (e.g., `player/name`). |
| | **Type Configuration:** Output type can be selected by clicking the icon to ensure type safety for connected inputs. | **Output:** Single data output port. |
| | | **Functionality:** Gets the variable value from the `NexusForge.Blackboard` singleton at runtime. |
| **Random Value** | Generates a random value based on configurable ranges or probability. | **Type Configuration:** Output type can be selected by clicking the icon on the output port. |
| | **Settings:** **Float/Int:** Provides Min and Max range fields. **Boolean:** Offers a "True probability" percentage field to configure the chance of returning `true`. | **Output:** Single data output port (type-matched). |
| **Localized Text** | Provides translatable string data for other nodes. | **Localization:** This node is **ALWAYS** localized and will appear in the Localization Window. |
| | **Output:** Single string output port. | **Functionality:** Supplies localized string text to inputs that accept string data (e.g., a **Dialog Node** input port). |

#### B. Conditional and Comparison Nodes

| Node Name | Purpose & Configuration | Connections & Functionality |
| :--- | :--- | :--- |
| **Conditional Value** | Provides one of two different data values based on a boolean condition. | **Inputs:** **Condition (Boolean):** The boolean result that determines the output. **True Value (Any):** Data output if the condition is `true`. **False Value (Any):** Data output if the condition is `false`. |
| | | **Output:** Single data output port (type-matched to the True/False inputs). |
| **Comparation** | Compares two data inputs and returns a boolean result. | **Inputs:** **Input A (Any)** and **Input B (Any)** for the values to be compared. |
| | **Operator Configuration:** The comparison operator (e.g., `==`, `>`, `<`) can be changed by clicking the icon between inputs A and B. | **Output:** Single boolean output port. |
| **Type Guard** | Ensures data integrity by verifying the input data type and providing a fallback. | **Input:** Single data input port. |
| | **Connection Logic:** When the output port is connected (e.g., to a string input), a fallback field matching that expected type appears on the node. | **Output:** Single data output port. |
| | **Fallback Field:** If the runtime data from the input port does not match the expected type, the value in the fallback field is used instead. (e.g., String: text field, Float/Int: spinbox, Bool: checkbox). |

#### C. Event and Method Nodes

| Node Name | Purpose & Configuration | Connections & Functionality |
| :--- | :--- | :--- |
| **Signal** | Prepares a signal to be emitted by an **Event** node. | **Settings:** Allows selection of signals defined on the `DiscourseAPI` class (`addons/nexus_forge/resources/parser/discourse_api.gd`). |
| | **Inputs:** Automatically spawns input ports matching the name and type of arguments defined in the selected signal's signature (e.g., `signal door_opened(fast: bool)` spawns a boolean input port named `fast`). | **Output:** Connects only to the **Emit Signal** input port of an **Event** node. |
| **Call Method** | Prepares a synchronous method call to be executed by an **Event** node. | **Settings:** Lists **ALL** methods defined in the `DiscourseAPI` class. |
| | **Inputs:** Automatically spawns input ports to match the arguments in the selected method's signature. | **Output:** Connects only to the **Call Method** input port of an **Event** node. |
| **Call Method (Return)** | Prepares a method call and provides its return value as data. | **Settings:** Lists **ONLY** methods defined in the `DiscourseAPI` class that have a return value. |
| | **Inputs:** Automatically spawns input ports to match the arguments in the selected method's signature. | **Output:** Single data output port. The type matches the method's return type; if the return type is not a basic data type (Int, Float, Bool, String), the output type defaults to **Any**. |
| **Event Data** | Executes synchronous events within the data graph (independent of the dialogue flow). | **Inputs:** Begins with one event input port. For an output to appear, a data-providing node must be connected to the **top-most** input port. |
| | **Event Execution:** The event logic (Set Variable, Call Method, Emit Signal) is executed in the order: **Set variable** → **Call method** → **Emit signal**. | **Output:** If an output port is spawned, its type matches the data type of the top-most input port. |

#### D. Utility Nodes (Visual and Resource Management)

| Node Name | Purpose & Configuration | Connections & Functionality |
| :--- | :--- | :--- |
| **Comment** | Provides space for text notes and documentation directly on the graph. | **Connections:** Does not connect to any other node. |
| **Resource** | A node that represents a path to a custom resource file. | **Configuration:** Features a text box where a user can drag and drop a file from the Godot FileSystem dock to automatically set the path. |
| | **Output:** Single output port of type **Resource**. This port is primarily designed to connect to the **Font Resource** and **Scene Resource** inputs on the **Dialog Setting** node. | **Functionality:** Provides the resource path as data (stored and transmitted as a string). |
| **Frame** | **(Note: This is technically a canvas element, not a node listed in the side panel.)** A visual group for holding multiple nodes. | **Configuration:** Double-clicking the top-center allows for a custom title. Buttons allow changing the tint color or removing the frame. |
| | **Functionality:** Moving the frame moves all contained nodes. Frames resize automatically when nodes are added or moved inside them. |

---

### VII. Advanced String Formatting and Localization

Discourse provides a powerful, multi-layered formatting system that allows dialogue text to be highly dynamic, context-aware, and fully localized.

The formatting syntax is processed in **Dialog Nodes**, **Choices Nodes**, and the **Phrase Section** of the Localization Window.

#### 7.1 Formatting Syntax Overview

All dynamic formatting is contained within curly braces `{}` and uses a special prefix to define the source of the data:

| Prefix | Name | Source | Use Case |
| :--- | :--- | :--- | :--- |
| **`{$...}`** | **Variable Access** | Retrieves data directly from the `NexusForge.Blackboard` singleton. | Inserting player name, currency count, or quest progress into text. |
| **`{! ...}`** | **Method Call** | Calls a function defined within the **DiscourseAPI** script and uses its return value. | Calculating damage, generating dynamic insults, or conditional pluralization. |
| **`{&...}`** | **Phrase Key** | Substitutes text with a globally defined, localized **Format Phrase** (created in the Localization Window). | Reusing complex, localized phrases like greetings or farewells. |

#### 7.2 Advanced Method Calls (`{! ...}`)

The method call syntax allows for powerful interaction with your game's underlying GDScript through the `DiscourseAPI` class.

* **Basic Call:** You call a method defined in `DiscourseAPI` and the node replaces the tag with the method's return value.
    * *Example:* `"You found {!get_item_count}"` calls the function `get_item_count()` and inserts the returned integer/string.

* **Argument Passing (Available in Nodes Only):** Arguments can be passed to the method by appending them after the function name, separated by a vertical bar (`|`).
    * *Example:* `{!get_character_display_name|jhon}` is equivalent to calling `get_character_display_name("jhon")` in code.

* **Nested Argument Passing:** You can nest calls, using results from other variables or methods as arguments:
    * **Variable as Argument:** `{!get_character_display_name|$player/name}`
        * *Result:* Calls `get_character_display_name(NexusForge.Blackboard.get_variable("player", "name"))`.
    * **Nested Method Calls (Chaining):** You can chain multiple function calls, where the inner function's result is passed to the outer function.
        * *Example:* `{!get_a|!get_b|!get_c}` is equivalent to calling `get_a(get_b(get_c()))`.
> [!WARNING]
> While powerful, creating large stacks of nested method calls is **NOT recommended**. It significantly increases complexity, reduces readability, and makes debugging difficult.

#### 7.3 Localization and Format Phrases (`{& ...}`)

Format Phrases allow you to define complex, reusable strings once and refer to them throughout your dialogue using a key.

* **Phrase Definition:** Defined in the **Format Phrase Section** of the Localization Window. The phrase itself can contain other formatting tags (`{$...}` or `{! ...}`).
    * *Example Key:* `GREETING` / *Default Text:* `"Hello {$player/name}"`

> [!IMPORTANT]
> **Top-Level Parsing Rule (Critical Distinction):**
> The formatting engine only processes the primary variable or method tags defined directly in the phrase's text. **Formatting does not recurse into the output of custom case substitutions.**
> * If the original phrase is `"Hello {$player/name}"`, and the custom case for the name "Jhon" is set to: `"Hello {$player/name} {$player/nickname}"`, the result will be: **`Hello Jhon {$player/nickname}`**.
> * The engine processes and substitutes the top-level `{$player/name}` correctly to `"Jhon"`, but it **does not** proceed to parse the resulting `{$player/nickname}` tag left behind in the substituted text.

* **Argument Restriction:** The advanced argument passing syntax (using `|`) is **not available** within the Phrase Section's definition field. A phrase like `"Hello {!get_player_nickname|$player/name}"` will attempt to call a function literally named `get_player_nickname|$player/name()`.

#### 7.4 Conditional Argument Formatting

This advanced feature, accessed via the pencil icon next to a phrase's definition in the Localization Window, allows for contextual string output based on data:

* **Purpose:** Ideal for handling pluralization, gender-specific text, or other conditional phrasing based on the value passed to the tag.
* **Case Definition:** Allows defining a **Default Case** and specific **Custom Cases**.
    * *Example:* For the tag `{!potion_count}` (which returns an integer):
        * *Custom Case 0:* `"I have no potions"`
        * *Custom Case 1:* `"I have one potion"`
        * *Default Case:* `"I have {!potion_count} potions"` (used for all numbers $>1$)

* **Result:** When the dialogue runs, the engine selects the case that matches the return value of `{!potion_count}` before inserting the final string.

> [!IMPORTANT]
> **Critical Note on Type Conversion:**
> When comparing a method's return value against the custom cases, the return value is **always converted to a string before comparison.**
>
> * If a method returns an integer (e.g., `1`), it is converted to the string `"1"` and compared against the string custom cases.
> * If a method returns a float (e.g., $1.0$), it is converted to the string `"1.0"`. Since Godot includes the decimal, this will **NOT** match a custom case defined as `"1"`. This distinction must be accounted for when defining custom cases for methods that might return floating-point numbers.

---

### VIII. Release and Export

Discourse utilizes an export plugin to ensure efficiency and performance in the final compiled project by separating the editor-specific data and integrating localization files seamlessly.

#### 8.1 Stripping Editor Data

* **Class Substitution:** The editor-time conversation resource (`EditorDiscourseDialog` class) is processed via the `EditorDiscourseDialog.convert_for_release()` function.
* **Release-Ready Resource:** This function returns a new resource of the class `ReleaseDiscourseDialog`.
* **Data Exclusion:** The resulting release file **will only contain the logic and structure** needed to run the dialogue flow. All text data is **stripped** from this logic file.

#### 8.2 PCK Integration and Localization Files

* **File Generation:** The exporter creates serializable resources (`DiscourseDialogLocale` objects) containing all text and format phrases for the conversation.
* **File Location:** These localization resources are saved by default to `res://localization/` (this path is configurable in **Project Settings -> NexusForge -> Localization Directory**).
* **Runtime Loading:** When `NexusForge.Discourse.load_dialog()` is called, the system automatically loads the relevant localization file (which contains the required text) along with the logic file.

---

### IX. Usage in GDScript (API Hooks)

The Discourse tool is accessed programmatically via the **`NexusForge.Discourse`** singleton.

#### 9.1 Signals

The singleton emits the following signals to inform your game logic about the conversation state:

| Signal Name | Arguments | When Emitted |
| :--- | :--- | :--- |
| **`dialog_started`** | None | Emitted when a conversation officially begins via the `next_dialog()` function. *Not* emitted if the dialogue was already loaded or running. |
| **`dialog_finished`**| None | Emitted when the conversation flow reaches its end. |
| **`dialog_paused`** | None | Emitted when the flow encounters a **Pause** node. |
| **`dialog_reached`** | `data: Dictionary` | Emitted when the flow reaches a **Dialog Node**. |
| **`options_reached`**| `options: Array[Dictionary]`| Emitted when the flow reaches a **Choices Node**. |

##### A. Data Structure for `dialog_reached`

The dictionary argument passed by `dialog_reached` contains all necessary data for display, based on connected setting nodes:

```gdscript
{
    "dialog_text": "Hello world",
    "character_id": &"Narrator"
    "persist": false,
    "scene": "res://path/to/scene.tscn",
    "font": "res://path/to/font.tres",
    "speed": 0.1,
    "display_name": "Mysterious Voice",
    "portrait_id": "shadowy_figure"
}
```
| Key | Purpose | Data type |
| :--- | :--- | :--- |
| `dialog_text` | Contains the text to be displayed. | `String` |
| `character_id` | The ID of the character the dialog comes from. | `StringName` |
| `persist` | A value representing if the textbox should remain on screen. | `Bool` |
| `scene` | A path to the scene the dialog is supposed to be displayed with. | `String` |
| `font` | A path to the font resource to use for this dialog. | `String` |
| `speed` | A value representing seconds-per-character. A value of `0.0` means dialog should appear instantly. | `Float` |
| `display_name` | An override for what name to display. | `String` |
| `portrait_id` | An override for what portrait to display. | `String` |


##### B. Data Structure and Progression for `options_reached`

The array argument passed by `options_reached` contains a list of available choices.

```gdscript
[
    {
        "unlocked": false, 
        "text": "Available option text", 
        "target": &"c76d7256-eded-4a8c-b501-532d23933799"
    }
    # ... more options
]
```
| Key | Purpose | Data type |
| :--- | :--- | :--- |
| `unlocked` | Represents if the option is available to be picked (Greyed out) | `Bool` |
| `text` | Will be the text to be displayed. If `unlocked` is `true` then `text` will be the lock hint. | `String` |
| `target` | The UUID of the next node this choice points to | `StringName` |

> [!NOTE]
> Reaching an Options Node stops the flow. Calling `next_dialog()` again will only re-emit `options_reached`. To proceed, you must:
> 1. Read the `target` UUID from the player's chosen option.
> 2. Call **`NexusForge.Discourse.set_dialog_id(uuid)`**.
> 3. Call **`NexusForge.Discourse.next_dialog()`** to proceed down that specific choice path.

#### 9.2 Public Variables and Objects

| Name | Type | Purpose |
| :--- | :--- | :--- |
| **`API`** | `DiscourseAPI` Instance | An instance of the underlying API class. Allows developers to change any variables or settings defined within the `DiscourseAPI` script at runtime. |
| **`language`** | `String` | The current language code (e.g., `"en"`) used for localization lookups. Changing this updates the localized text provided by subsequent signals. |
| **`region`** | `String` | The current country code (e.g., `"US"`). Combined with `language`, this forms the full locale. Changing this updates the localized text provided by subsequent signals. |

#### 9.3 Functions

| Function Signature | Purpose and Usage |
| :--- | :--- |
| **`load_dialog(path: String, starting_id: String = "")`** | Loads a conversation resource (`.tres`) from the given `path`. If provided, the optional `starting_id` sets the initial position. The `starting_id` can be either the **Node ID** (name given in the bottom-left panel) or the **Node's UUID**. |
| **`set_dialog_id(id: String)`** | Manually sets the current position within the loaded conversation graph. The `id` can be a Node ID or a UUID. **Note:** If `load_dialog()` is called afterward, this ID will be overridden. |
| **`next_dialog()`** | Advances the conversation flow one step. **Behavior:** If a dialog has not started, it emits `dialog_started`. If the flow hits an end node, it emits `dialog_finished`. If called after a dialog has finished (without a subsequent `set_dialog_id()`), the conversation will restart from the **Entry Node**. |

#### 9.4 Advanced Configuration (Manual Script Edit)

For advanced users, two constants can be modified in the parser base script (`addons/nexus_forge/resources/parser/discourse_parser_base.gd`) to adjust core behavior:

1.  **`RANDOM_DEFAULT_WEIGHT`**: Defines the base integer weight used for all options in a **Random Select** node when no explicit weight is provided.
2.  **`FLOAT_SNAP`**: Defaults to `0.01`. This value defines the snapping point (or cutoff) for floats generated by the **Random Value** node in float mode. (e.g., a snap of `0.01` cuts `1.25698` to `1.25`).