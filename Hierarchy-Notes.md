A Hierarchy Note is a separate note with an outline. This serves as a way to create a Breadcrumbs structure without having to add metadata to every note.
Simply create a table-of-contents-like outline, and Breadcrumbs will treat it as a parent-child structure.

To use this new feature, go to the "Hierarchy Notes" settings tab to tell Breadcrumbs:

1. Which notes to look at, and
2. Which type of ↑ relation to treat the items as.
3. Which type of ↓ relation to treat the items as.

(For 2. and 3., you can give it one, or the other, neither, or both. It will only fill in the relations you give it)

## Indentation

You will need to use indentation to indicate the child structure. You can use any number of tabs or spaces for each level of depth, but just be consistent.

Here is a working example:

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
As long as all the columns are in line, things should work.

## Other content in the hierarchy note

Currently, the hierarchy note can have markdown list items `- [[A]]`, blanks lines, and yaml frontmatter. 
So this example is also allowed:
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