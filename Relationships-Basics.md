Breadcrumbs works by reading the manually created relationships in your vault.
I'm going to use the terms `parents`, `siblings` and `children` to refer to these relations, but you can call them whatever you want in your vault.

## Usage

If you want note `A` to be the parent of note `B`, then you can put the following into the frontamtter of note `B`: `parent: [[A]]`.
Now Breadcrumbs will see this relation:

![](https://i.imgur.com/2SxovA0.png)

You can also use [Dataview](https://github.com/blacksmithgu/obsidian-dataview) inline fields to add the same relations to your notes. If you have the Dataview plugin enabled, you can add the same relation in the **content** of the note: `parent:: [[A]]` (note the double colon for inline fields `::`)

![](https://i.imgur.com/uk85TsZ.png)

## Directions

No matter what you call the relationships, they all indicate some direction in a hierarchy.

The three directions used in Breadcrumbs are `↑`, `→`, and `↓`.

We can say `A` is above `B` (↑).

`C` is on the same level as `D` (→).

Or `E` is below `F` (↓).