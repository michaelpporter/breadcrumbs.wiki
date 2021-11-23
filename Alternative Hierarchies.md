# Alternative Hierarchy Building

Breadcrumbs gives you a few ways to build your hierarchy without having to manually specify each individual link in your notes.

## Folder Indexes

This feature lets you add to your hierarchy using your existing folder structure.

Go to a note you want to act as the index, and add `BC-folder-note: true` to it's metadata. This will take all _other_ notes in that folder, and have them point upwards to that folder note.

By default, it will use the first `up` field name it can find. But you can also specify which up field name to use by adding `BC-folder-note-up: fieldName` to the folder note's metadata.

![](https://imgur.com/DvcBoRy.gif)

## Tag Indexes

Similarly to [Folder Indexes](Alternative%20Hierarchies.md#folder-indexes), you can use your existing _tag_ structure to set up hierarchies.

Choose the note you'd like to act as the index, and add `BC-tag-note: #Tag` to the note's metadata. This will take all _other_ notes with that tag, and have them point upwards to that tag note.

By default, it will use the first `up` field name it can find. But you can also specify which up field name to use by adding `BC-tag-note-up: fieldName` to the folder note's metadata.

![](https://imgur.com/eONpeWH.gif)

## Hierarchy Notes

A Hierarchy Note is a separate note with an outline. This serves as a way to create a Breadcrumbs structure without having to add metadata to every note.
Simply create a table-of-contents-like outline, and Breadcrumbs will treat it as a parent-child structure.

To use this new feature, go to the "Hierarchy Notes" settings tab to tell Breadcrumbs:

1. Which notes to look at, and
2. Which type of ↑ relation to treat the items as.

### Example

This example will add the listed items to the Breadcrumbs hierarchy.

`1` is the parent of `1.1` and `1.2`.

`1.1` has no children.

`1.2` is the parent of `1.2.1`, `1.2.2`, and `1.2.3`.

and so on...

```md
- [[1]]
  - [[1.1]]
  - [[1.2]]
    - [[1.2.1]]
    - [[1.2.2]]
      - [[1.2.2.1]]
    - [[1.2.3]]
  - [[1.3]]
- [[2]]
  - [[2.1]]
    - [[2.1.1]]
      - [[2.1.1.1]]
```

### Other content in the hierarchy note

Breadcrumbs only considers list items, so you can have any other content in the note, as long as Obsidian can tell what the parent of each item is.

So this is allowed:

```md
---
parent: [[A]]
---

- [[1]]

  - [[1.1]]

  - [[1.2]]

    - [[1.2.1]]

  - [[1.3]]
```

### Specifying Different Up Fields

You can tell Breadcrumbs to override the default up field name, by putting the field name you want before the note:

```md
- [[1]]
  - parent [[1.1]]
  - up [[1.2]]
  - top [[1.3]]
```

Will mean:

- `1.1 -parent-> 1`
- `1.2 -up-> 1`
- `1.3 -top-> 1`


## CSV Breadcrumbs

This feature allows you to set up hierarchies in your vault using a CSV file located in your vault.

This pairs well with [MetadataFrame](https://github.com/SkepticMystic/metadataframe).

### How to Use

- You give it the path to a CSV file in your vault (See the [settings tab options](https://github.com/SkepticMystic/breadcrumbs/wiki/Settings#CSV-Breadcrumb-Paths)).

![](https://i.imgur.com/qbTs5Ph.png)

- You have to have a column called `file` with the note name in it (not the path, and don't add .md)
- Then each other column must be a field name from your hierarchies.
- Make sure to `Refresh Index` for the changes to take effect

This is a working example, assuming all files exist in your vault, and you have a field name called `parent`

```csv
file, up
test, testP
1, 2
another, parent
```
