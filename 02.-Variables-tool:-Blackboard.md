# I. Introduction to Blackboard

## 1.1 Purpose: Fast creating and access to global data.

The **Blackboard** tool (Singleton: `NexusForge.Blackboard`, Class: `BlackboardData`) is the central, reliable manager for all **game-wide variables, settings, and global state** (the "global memory" of the game).

It provides a single source of truth for dynamic data that is accessible across all game systems and tools.

## 1.2 Design philosophy:

* **Availability:** Provide a way to set and share data between different modules seamlessly.
* **Interactivity:** Blackboard is accessed by `Discourse` to allow for the creation of dynamic dialogs.
* **Quick access:** Blackboard uses a 2-level nested dictionary and StringNames to access its data, making it quick and efficient compared to other global data managers.
* **Dynamic:** Blackboard is designed to mimic a directory browser, allowing you to create folders full of variables AND other folders.
* **No collisions**: Unlike directory browsers and other global data managers **it is not possible for folders and variables to collide**, meaning that **you can have a variable player next to a folder player without one overwriting the other**.

## 1.3 Storage

All Blackboard data is stored within a single **`BlackboardData`** resource file which you can create wherever you like. The path to this resource is saved in Project Settings and loaded automatically.

> [!NOTE]
> The editor interface is restricted to creating and editing only the basic types: `Int`, `Float`, `Bool`, and `String`.<br/>
> In-game and through manual external editing you can store **any serializable Godot data type** (e.g., Arrays, Dictionaries, Vector2, etc.) using the API. These complex values will be displayed by their type name in the editor but cannot be edited visually.

---

# II. The Editor Interface

## 2.1 Folder Hierarchy (Left Panel)

This section manages the top-down organization of the data structure.

* **Top-Level Creation:** Next to the folder search field, there is a button with a **Folder and a Green '+' icon**. Clicking this button creates a **new top-level folder**.
* **Folder Item Controls:** Each folder item includes two buttons on its right side:
    1.  **Add Subfolder:** A button featuring a **Folder with a Green '+' icon**. Clicking this creates a new subfolder nested within the current item.
    2.  **Delete Folder:** A **Trash Bin icon**. Clicking this requires confirmation before recursively deleting the selected folder and all its contents (subfolders and variables).
* **Renaming:** Folder names can be edited by **double-clicking** the name in the tree.

> [!NOTE]
> When creating a new folder, it'll be created at the bottom of the tree view. This order is **NOT** preserved, as when the engine launches
> all existing folders will be sorted alphabetically.

## 2.2 Variable View (Right Panel)

This section shows the contents of the currently selected folder.

* **Creation:** The header provides quick-access buttons to create variables of basic types (`Int`, `Float`, `Bool`, `String`).
* **Variable List:** Variables are displayed showing their Name and Value (or Type if complex).
* **Copy Path Utility:** A **copy button** next to each variable copies its full path (e.g., `"player/stats/health"`) to the clipboard, ready for use in other Nexus Forge tools like **Discourse**.
* **Editing:** Variable names and basic type values can be edited by double-click them.
* **Sorting:** Pressing on a column title will sort the variables based on the column you clicked (by name or type). Newly created variables will **NOT** spawn sorted.

---

# III. Usage in GDScript (API Hooks)

The API is accessed via the `NexusForge.Blackboard` singleton. All functions use `String` for folder paths and **`StringName`** for variable keys for optimized lookups.

## 3.1 Data Setting and Creation

> [!NOTE]
> On any function that takes a folder path, the path will be cleaned using `String.simplify_path()` in order to make the paths reliable. This means
> a path like `/player/data//health/ `will turn into `player/data/health`.

| Function Signature | Purpose | Notes |
| :--- | :--- | :--- |
| **`set_variable(folder_path: String, variable_key: StringName, variable: Variant)`** | Sets the value of a variable. | If `variable` is passed as **`null`**, the key-value pair is **erased** to save memory. |
| **`create_folder(path: String)`** | Creates the full folder path structure (e.g., `a/b/c`). | Skips creation if a folder already exists to prevent data loss. |
| **`erase_folder(path: String)`** | Deletes the specified folder and all its contents recursively. | Use with caution as it erases the folder's variables **and its subfolders**. |
| **`clear()`** | Clears the entire Blackboard (all folders and variables). | |

> [!NOTE]
> `create_folder` creates a directory recursively. Meaning that you can create a complete nested folder structure with just one call.

> [!WARNING]
> The function `set_variable()` expects the folder on `folder_path` to already exist. Trying to set a variable on an inexistent folder will cause a crash.

## 3.2 Data Retrieval

| Function Signature | Purpose | Notes |
| :--- | :--- | :--- |
| **`get_variable(folder: String, variable: StringName)`** | Retrieves the variable value. | Returns **`null`** if the `folder` or `variable` doesn't exist. |
| **`variables(folder: String)`** | Returns an Array of all variable keys (**`StringName`**) in the folder. | |
| **`folders(at: String = "")`** | Returns an Array of all immediate subfolders in the `at` path. | `at` defaults to `""` (top level). |

## 3.3 Existence Checks

| Function Signature | Purpose | Notes |
| :--- | :--- | :--- |
| **`has_variable(folder: String, variable: StringName)`** | Checks if the variable key exists in the folder. | |
| **`has_folder(path: String)`** | Checks if the folder path exists. | |
| **`is_folder_empty(path: String)`** | Returns `true` if the folder has no variables, or if the path doesn'T exist. | |