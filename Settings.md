Breadcrumbs comes with many settings to let you customise your experience with it.
These are broken down into:

- Metadata Field Names
- General Settings
- Matrix/List View
- Trail/Grid View
- Debugging

## Metadata Field Names

Here is where you set the names you will use to create the various [relationships](https://github.com/SkepticMystic/breadcrumbs/wiki/Relationships---Basics) in your vault.

### Parent Metadata Field

The key name you use as the parent field.

### Sibling Metadata Field

The key name you use as the sibling field.

### Child Metadata Field

The key name you use as the child field.

## General Settings

### Refresh Interval

Enter an integer number of seconds to wait before Breadcrumbs auto-refreshes its data. This would update the matrix view and the trail if either are affected. (Set to 0 to disable autorefreshing)

## Matrix/List View

These settings apply to the [Matrix/List View](https://github.com/SkepticMystic/breadcrumbs/wiki/Views)

### Show Matrix or List view by default

When Obsidian first loads, which view should it show? On = Matrix, Off = List

### Show all field names or just relation types

This changes the headers in matrix/list view. You can have the headers be the list of metadata fields for each relation type (e.g. `parent, broader, upper`). Or you can have them just be the name of the relation type, i.e. 'Parent', 'Sibling', 'Child'. On = show the full list of names.

### Show Relationship Type

Show whether a link is real or implied. A real link is one you explicitly put in a note. E.g. parent:: [[Note]]. An implied link is the reverse of a real link. For example, if A is the real parent of B, then B must be the implied child of A.

## Trail/Grid View

These settings apply to the [Trail/Grid View](https://github.com/SkepticMystic/breadcrumbs/wiki/Views)

### Show Breadcrumbs

Show a trail of notes leading from your index note down to the current note you are in (if a path exists)

### Trail or Table or Both

Wether to show the regular breadcrumb trails, the table view, neither, or both. 1 = Only Trail, 2 = Only Grid, 3 = Both

### Index/Home Note(s)

The note that all of your other notes lead back to. The parent of all your parent notes. Just enter the name. So if your index note is `000 Home.md`, enter `000 Home`. You can also have multiple index notes (comma-separated list). The breadcrumb trail will show the shortest path back to any one of the index notes listed. You can now leave this field empty, meaning the trail will show a path going as far up the parent-tree as possible.

### Default: All or Shortest

If multiple paths are found going up the parent tree, should all of them be shown by default, or only the shortest? On = all, off = shortest

### Breadcrumb trail separator

The character to show between crumbs in the breadcrumb trail. The default is '→'

### No path found message

The text to display when no path to the index note was found, or when the current note has no parent (this happens if you haven't chosen an index note)

### Respect Readable Line Length

Should the breadcrumbs trail adjust its width to the readable line length, or use as much space as possible? On = use readable line length.

## Create Index

Settings for the [Create Index](https://github.com/SkepticMystic/breadcrumbs/wiki/Create Index) functionality

### Wikilink Brackets

Whether or not to add wikilink brackets around the items of the generated index

## Debugging

Enabling these settings will help in debugging any issues you may be having. If everything is working as expected, you can leave these off.

### Debug Mode

Toggling this on will enable a few console logs to appear when use the matrix/list view, or the trail.

### Super Debug Mode

Toggling this on will enable ALOT of console logs
