## Commands

Breadcrumbs adds a few commands to the command palette.

### Rebuild Graph

This command rebuilds the Breadcrumbs graph. This is useful if you've made changes to your notes, and want to see them reflected in the graph.

#### Rebuild Graph Settings

-   **Notify on Rebuild**: Show a notification when the graph is rebuilt. The notification will show a summary of any errors that occurred during the rebuild.
-   **Triggers**: Choose to automatically run the command when you change notes, or when you save a note.

### Create List Index

This command builds a nested markdown list of all paths in a given direction from the current note. It then copies this list to the clipboard.

For example:

```md
-   [[A]]
    -   [[B]]
        -   [[C]]
    -   [[D]]
-   [[E]]
    -   [[F]]
```

> [!TIP]
> The output format matches the required format for the [List Note](#list-notes) edge source. So you can paste this list into a note, and then use it as a List Note.

#### Create List Index Settings

-   **Hierarchy**: Choose the hierarchy to use for the list. "All" will traverse all hierarchies (while still keeping the paths separate).
-   **Direction**: Choose the direction to traverse in the list.
-   **Link Kind**: Choose the kind of links to use in the list. Options include "wiki", "markdown", and "none".
-   **Indent**: Choose the string to use for indentation in the list (e.g. ` `, `\t`).

### Jump to First Neighbour

These commands let you quickly jump around your Breadcrumgs graph. For each of the 5 directions, and each individual field in your hierarchies, there is a command to jump to the first neighbour in that direction/field.

### Freeze Breadcrumbs to File

This command takes all the _implied_ edges leaving the current note, and makes them explicit by writing them to the file in the format you choose.

#### Freeze Breadcrumbs Settings

-   **Destination**: Choose where to write the edges to. Either as [frontmatter links](#frontmatter-links), or [Dataview links](#dataview-links).

### Thread

This command creates a new note, and adds a Breadcrumbs edge to it from the current note. This is useful for quickly creating a new note in the context of the current note.

#### Thread Settings

-   **Destination**: Choose where to write the edges to. Either as [frontmatter links](#frontmatter-links), [Dataview links](#dataview-links), or none.
-   **Target Path Template**: Choose a template for the path of the new note. This can include placeholders for:
    -   `{{source.folder}}`: The folder of the current note.
    -   `{{source.path}}`: The path of the current note.
    -   `{{source.basename}}`: The basename of the current note.
    -   `{{attr.field}}`: The Breadcrumbs field used to thread the new note.
