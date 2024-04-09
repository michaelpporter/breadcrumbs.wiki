## Explicit Edge Sources

There are many ways to add directed edges to the graph. I'll start with the most basic, manual approach.

### Typed Links

_Typed links_ are the most basic, manual way to add edges to the graph. They can be added in two ways.

#### Frontmatter Links

In the YAML frontmatter of your note, you can add key/value pairs indicating a directed link to another note:

```yaml
---
parent: "[[A]]"
child: ["[[B]]", "[[C]]"]
---
```

This tells Breadcrumbs that the "parent" of the current note is "A", and that its two "children" are "B" and "C".

[![](https://mermaid.ink/img/pako:eNotjj8LwjAUxL9KeIOk0A7-mTIIaldddMzySF5tsElKfEWk9Lub1t503O84bgQTLYGCposf02Ji8ah1EFlbeYtMhagq0WOiwNkdxU6eipXPxLSuswvYy3MhNuIgLyuHEjwlj87m-XHONHBLnjSobC2mlwYdptzDgeP9GwwoTgOVMPQWmWqHz4QeVIPdO6dkHcd0_f9dbk8_SUc5Cw?type=png)](https://mermaid.live/edit#pako:eNotjj8LwjAUxL9KeIOk0A7-mTIIaldddMzySF5tsElKfEWk9Lub1t503O84bgQTLYGCposf02Ji8ah1EFlbeYtMhagq0WOiwNkdxU6eipXPxLSuswvYy3MhNuIgLyuHEjwlj87m-XHONHBLnjSobC2mlwYdptzDgeP9GwwoTgOVMPQWmWqHz4QeVIPdO6dkHcd0_f9dbk8_SUc5Cw)

#### Dataview Links

If you have the [Dataview](https://github.com/blacksmithgu/obsidian-dataview) plugin enabled, you can use their format of metadata as well. In the _content_ of a note:

```
parent:: [[A]]
child:: [[B]], [[C]]
```

This creates the same structure as the [frontmatter links](#frontmatter-links) method above.

##### Markdown Links

If you have Dataview enabled, Breadcrumbs will automatically detect and add edges from _markdown links_. These take the following format:

```md
field:: [note name](path/to/note.md)
```

### Tag Notes

_Tag Notes_ allow you to leverage your existing tag structure. You can turn a note into a tag note by adding the following to your frontmatter:

```yaml
BC-tag-note-tag: "#tag"
BC-tag-note-field: <field>
```

Where `<field>` is one of your Breadcrumbs fields. This will tell Breadcrumbs to find all notes with the tag `#tag`, and add edges from the current note to those tagged notes using the field you specify.

#### `BC-tag-note-exact`

If you want to only add edges to notes that _exactly_ match the tag, you can add the `BC-tag-note-exact` field to the frontmatter of the tag note.

```yaml
BC-tag-note-exact: true
```

If you don't add this field, Breadcrumbs will add edges to all notes that _contain_ the tag. e.g. `#tag/child` contains `#tag`.

### Regex Notes

_Regex Notes_ allow you to leverage your existing note name structure. You can turn a note into a regex note by adding the following to your frontmatter:

```yaml
BC-regex-note-regex: <regex>
BC-regex-note-field: <field>
```

Where `<regex>` is a valid JavaScript regex (without the surrounding `/`), and `<field>` is one of your Breadcrumbs fields. This will tell Breadcrumbs to find all notes that match the regex (using the _full path_ of the note), and add edges from the regex note to the matches using the field you specify.

> [!NOTE]
> The `BC-regex-note-regex` value gets passed directly to the Javascript [`RegExp`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp) constructor.

#### `BC-regex-note-flags`

You can also add flags to the regex by adding the `BC-regex-note-flags` field to the frontmatter of the regex note.

```yaml
BC-regex-note-flags: <flags>
```

Where `<flags>` is a string of any combination of `g`, `i`, and `m` (for global, case-insensitive, and multi-line, respectively). e.g. `gim` would add all three flags.

#### Regex Note Settings

- **Default field**: Choose a fallback field to use when only `BC-regex-note-regex` is present. This is useful if you have a _lot_ of regex notes, and don't want to add the `BC-regex-note-field` to each one.

### List Notes

_List Notes_ allow you to leverage your existing bullet list structure. You can turn a note into a list note by adding the following to your frontmatter:

```yaml
BC-list-note-field: <field>
```

Where `<field>` is one of your Breadcrumbs fields. The structure of a List Note is as follows:

```md
- [[A]]
  - [[B]]
    - [[C]]
  - [[D]]
```

In this example, `A` goes down to `B` and `D`, and `B`goes down to `C` (assuming the field you used is `down`).

[![](https://mermaid.ink/img/pako:eNpVjzEPgjAQhf9Kc1NJYBB16WCiMqKDrl0u9NBG2ppyhBjCf7fKxC3v8uXlvbwJmmAIFLRdGJsnRhb1TXuRbiNr27O4BqZMFIUwYfRJD6KUxzXYytMa7OQ5W0LKFd_LKoMcHEWH1qTW6efSwE9ypEGl12B8adB-Tj4cONw_vgHFcaAchrdBpsriI6ID1WLXJ0rGcoiXZcZ_zfwFMOY_Hg?type=png)](https://mermaid.live/edit#pako:eNpVjzEPgjAQhf9Kc1NJYBB16WCiMqKDrl0u9NBG2ppyhBjCf7fKxC3v8uXlvbwJmmAIFLRdGJsnRhb1TXuRbiNr27O4BqZMFIUwYfRJD6KUxzXYytMa7OQ5W0LKFd_LKoMcHEWH1qTW6efSwE9ypEGl12B8adB-Tj4cONw_vgHFcaAchrdBpsriI6ID1WLXJ0rGcoiXZcZ_zfwFMOY_Hg)

#### Field Overrides

By default, each item in the list will use the `BC-list-note-field` value to add edges. But you can override this on a per-item basis by adding the field _before_ the link.

```md
---
BC-list-note-field: down
---

- [[A]]
  - child [[B]]
```

In this example, `List Note` -down-> `A`, but `A` -child-> `B`.

[![](https://mermaid.ink/img/pako:eNoljjELwjAUhP9KeFML7aBuGQTFsTromuWR92qDTSLpK0VK_7sx3nLHx3HcCjYSg4Z-jIsdMInq7iaorF3VuUnULQrXqm0VxSVkP6p9dSrADm6kQg7VuYYGPCePjvLa-pswIAN7NqBzJEwvAyZsuYezxMcnWNCSZm5gfhMKXxw-E3rQPY5TpkxOYrr-75WX2xezITYI?type=png)](https://mermaid.live/edit#pako:eNoljjELwjAUhP9KeFML7aBuGQTFsTromuWR92qDTSLpK0VK_7sx3nLHx3HcCjYSg4Z-jIsdMInq7iaorF3VuUnULQrXqm0VxSVkP6p9dSrADm6kQg7VuYYGPCePjvLa-pswIAN7NqBzJEwvAyZsuYezxMcnWNCSZm5gfhMKXxw-E3rQPY5TpkxOYrr-75WX2xezITYI)

#### `BC-list-note-exclude`

By default, the list note itself links to the top-level list items. You can exclude this behaviour by adding the `BC-list-note-exclude` field to the frontmatter of the list note.

```yaml
BC-list-note-exclude: true
```

[![](https://mermaid.ink/img/pako:eNpVjj0LwjAQhv9KuCmBdvFjySCoHXXRNcuRXG2xSSQmFCn9754fS9_lXh4ejncCGx2BhnaIo-0wZXG6mCA4K7lXoq6Fi2PguxNreViCjTyqv7vgW9koqMBT8tg7fj59LAO5I08GNFeH6W7AhJk9LDleX8GCzqlQBeXhMFPT4y2hB93i8GRKrs8xnX9rv6PnN462OCA?type=png)](https://mermaid.live/edit#pako:eNpVjj0LwjAQhv9KuCmBdvFjySCoHXXRNcuRXG2xSSQmFCn9754fS9_lXh4ejncCGx2BhnaIo-0wZXG6mCA4K7lXoq6Fi2PguxNreViCjTyqv7vgW9koqMBT8tg7fj59LAO5I08GNFeH6W7AhJk9LDleX8GCzqlQBeXhMFPT4y2hB93i8GRKrs8xnX9rv6PnN462OCA)

#### `BC-list-note-neighbour-field`

Normally, only the parent/child relationships are added. But you can also add edges based on the _neighbours_ of each list item. This is useful for adding sibling/next/prev relationships.

```yaml
BC-list-note-neighbour-field: <field>
```

Where `<field>` is one of your Breadcrumbs fields.

In the first List Note example above, this would add edges from `B` to `D`.

[![](https://mermaid.ink/img/pako:eNpVz7EOgjAQBuBXaW4qCQyCLh1MVEZ00LVLQw9tpK0pR9AQ3t0iLtxyly-Xy_0j1F4jCGhaP9QPFYhVV-lYrA2vTEfs4gkTlmVM-8HFvmc5P6yh4Mc1bPkpWY7kK9_x8u_F7A7ftDikYDFYZXR8ZZxXJNADLUoQcdQqPCVIN8U91ZO_fVwNgkKPKfQvrQhLo-5BWRCNaruoqA35cF6y_SJOX71eRAE?type=png)](https://mermaid.live/edit#pako:eNpVz7EOgjAQBuBXaW4qCQyCLh1MVEZ00LVLQw9tpK0pR9AQ3t0iLtxyly-Xy_0j1F4jCGhaP9QPFYhVV-lYrA2vTEfs4gkTlmVM-8HFvmc5P6yh4Mc1bPkpWY7kK9_x8u_F7A7ftDikYDFYZXR8ZZxXJNADLUoQcdQqPCVIN8U91ZO_fVwNgkKPKfQvrQhLo-5BWRCNaruoqA35cF6y_SJOX71eRAE)

#### List Note Settings

- **Default Neighbour Field**: Choose a default field to use for the neighbour relationships. This is useful if you have a _lot_ of list notes, and don't want to add the `BC-list-note-neighbour-field` to each one.

### Dendron Notes

If you use the [Dendron](https://www.dendron.so/) note-taking system, Breadcrumbs can leverage the structure of your note names. For example, if you have the following notes:

- `A`
- `A.B`
- `A.B.C`

Breadcrumbs will add edges from `A.B.C` to `A.B` to `A` using the field you specify.

[![](https://mermaid.ink/img/pako:eNpNjjELwjAQhf9KuKmFtqBuGYSqoy66ZjmSqw02TTkTREr_u1ddfMPj8fHueDPY6Ag0dEN82R45qfPVjEq0Kdrm0BxLVdcqT-J7tV3RP9gVbQkVBOKA3smbeb01kHoKZEBLdMgPA2ZcpIc5xdt7tKATZ6ogTw4TnTzeGQPoDoenUHI-Rb78dn3nLR98sTJV?type=png)](https://mermaid.live/edit#pako:eNpNjjELwjAQhf9KuKmFtqBuGYSqoy66ZjmSqw02TTkTREr_u1ddfMPj8fHueDPY6Ag0dEN82R45qfPVjEq0Kdrm0BxLVdcqT-J7tV3RP9gVbQkVBOKA3smbeb01kHoKZEBLdMgPA2ZcpIc5xdt7tKATZ6ogTw4TnTzeGQPoDoenUHI-Rb78dn3nLR98sTJV)

#### Dendron Note Settings

- **Enable**: Toggle Dendron notes on or off.
- **Field**: Choose the field to use for the edges.
- **Delimiter**: Choose the delimiter you use in your Dendron notes. This is generally a period (`.`), but can be anything you like.
- **Display Trimmed**: Choose to display the trimmed note name. This will remove the prefix from the note name, so `A.B.C` will be displayed as `C`.

### Johnny Decimal Notes

If you use the [Johnny Decimal](https://johnnydecimal.com/) note-taking system, Breadcrumbs can leverage the structure of your note names. For example, if you have the following notes:

- `10 Work`
- `10.20 Project A`
- `10.20.a Task 1`

Breadcrumbs will add edges from `10.20.a Task 1` to `10.20 Project A` to `10 Work` using the field you specify.

[![](https://mermaid.ink/img/pako:eNpVjrEOgkAMhl-l6SQJEMDtBidHTYyauNzScEUQjiPH3WAI726VyQ5N83_Nn2_B2hlGhU9PUwunqx5BptyVRV4VOcGd5h7KBLIM4iT7ANXG4OLdi-vwD_cC4eF8n2CKlr2lzkj78q3VGFq2rFHJabihOASNelzllWJwt_dYowo-copxMhT42JF4WVQNDbOkbLrg_Hkz_omvH0ugOa0?type=png)](https://mermaid.live/edit#pako:eNpVjrEOgkAMhl-l6SQJEMDtBidHTYyauNzScEUQjiPH3WAI726VyQ5N83_Nn2_B2hlGhU9PUwunqx5BptyVRV4VOcGd5h7KBLIM4iT7ANXG4OLdi-vwD_cC4eF8n2CKlr2lzkj78q3VGFq2rFHJabihOASNelzllWJwt_dYowo-copxMhT42JF4WVQNDbOkbLrg_Hkz_omvH0ugOa0)

#### Johnny Decimal Note Settings

- **Enable**: Toggle Johnny Decimal notes on or off.
- **Field**: Choose the field to use for the edges.
- **Delimiter**: Choose the delimiter you use in your Johnny Decimal notes. This is generally a period (`.`), but can be anything you like.

### Dataview Notes

_Dataview Notes_ allow you to use the [Dataview plugin](https://github.com/blacksmithgu/obsidian-dataview) query engine to add edges to the graph. You can turn a note into a dataview note by adding the following to your frontmatter:

```yaml
BC-dataview-note-query: <query>
BC-dataview-note-field: <field>
```

Where `<query>` is a valid Dataview query, and `<field>` is one of your Breadcrumbs fields. Breadcrumbs will ask Dataview for all notes that match the query, and add edges from the current note to those notes using the field you specify.

For example, the following query will add child edges from the current note to all notes that contain the tag `#tag` and are in the folder "Folder":

```yaml
BC-dataview-note-query: "#tag" AND "Folder"
BC-dataview-note-field: child
```

> [!TIP]
> The `query` is passed directly to the Dataview `pages` method, which you can test out in the Obsidian console with `app.plugins.plugins.dataview.api.pages('<query>', app.workspace.getActiveFile()?.path ?? "")`

### Date Notes

_Date Notes_ allow you to leverage your existing daily notes structure. You can enable Date Notes globally in the settings, under Date Notes. For example, if you have the following notes:

- `2022-01-01`
- `2022-01-02`
- `2022-01-03`

Breadcrumbs will add edges from `2022-01-01` to `2022-01-02`, to `2022-01-03` using the field you specify.

[![](https://mermaid.ink/img/pako:eNpVjjELwjAQhf9KuMlCC226ZXBy1EXXLEdztcUmKfGCSul_99SheDy4477H4y3QRUdgoJ_ioxswsTqebVAyzU7XWld1IypUValAT5a9V3oj-p-0G2kLKMFT8jg6yV8-oRZ4IE8WjJwO082CDav4MHO8vEIHhlOmEvLskOkw4jWhB9PjdJcvuZFjOv0Kf3uvb3hzN54?type=png)](https://mermaid.live/edit#pako:eNpVjjELwjAQhf9KuMlCC226ZXBy1EXXLEdztcUmKfGCSul_99SheDy4477H4y3QRUdgoJ_ioxswsTqebVAyzU7XWld1IypUValAT5a9V3oj-p-0G2kLKMFT8jg6yV8-oRZ4IE8WjJwO082CDav4MHO8vEIHhlOmEvLskOkw4jWhB9PjdJcvuZFjOv0Kf3uvb3hzN54)

> [!TIP]
> Refer to the Luxon documentation for the full list of date formats: https://moment.github.io/luxon/#/parsing?id=table-of-tokens.

#### Date Note Settings

- **Enable**: Toggle Date Notes on or off.
- **Field**: Choose the field to use for the edges.
- **Date Format**: Choose the date format you use for your daily notes (e.g. `YYYY-MM-DD`).
- **Stretch to Existing**: If there is a gap from one day to another, should the next note be the unresolved one in _one day_ or should it "stretch" to the next resolved (existing) note?

### Folder Notes

_Folder Notes_ allow you to leverage your existing folder structure. You can turn a note into a folder note by adding the following to your frontmatter:

```yaml
BC-folder-note-field: <field>
```

Where `<field>` is one of your Breadcrumbs fields. Breadcrumbs will add edges from the current note to all _other_ notes in the same folder, using the field you specify.

[![](https://mermaid.ink/img/pako:eNo1jjELwkAMhf9KyCAWWkTdbhCUrk463hKa1B727iReqVL63z2VviXvJeHxTdhEFjTY9nFsOtIE19oGyNqu29iz6MYFllcBVQUcx5DnAXbL7VjACvZLOhVYohf15Dh3Tt8ii6kTLxZNtkx6t2jDnP9oSPHyDg2apIOUODyYktSObkoeTUv9M2-FXYp6_kP-WOcP2Ns5uQ?type=png)](https://mermaid.live/edit#pako:eNo1jjELwkAMhf9KyCAWWkTdbhCUrk463hKa1B727iReqVL63z2VviXvJeHxTdhEFjTY9nFsOtIE19oGyNqu29iz6MYFllcBVQUcx5DnAXbL7VjACvZLOhVYohf15Dh3Tt8ii6kTLxZNtkx6t2jDnP9oSPHyDg2apIOUODyYktSObkoeTUv9M2-FXYp6_kP-WOcP2Ns5uQ)

#### `BC-folder-note-recurse`

By default, Breadcrumbs will only add edges to notes in the _immediate_ folder. If you want to add edges to notes in _all_ subfolders, you can add the `BC-folder-note-recurse` field to the frontmatter of the folder note.

```yaml
BC-folder-note-recurse: true
```

[![](https://mermaid.ink/img/pako:eNo1j08LwjAMxb9KyUEcbIh_Tj0Ijl096bGXuGSuuLbStUwZ--526nLJ-yWB9zJC7YhBQtO5oW7RB3GtlBWptuvGdcR-oy3xKxNFIcgNNvWj2C27UyZWYr9QOdNhoT7e_gozyMGwN6gpeY2zgYLQsmEFMklC_1Cg7JTuMAZ3edsaZPCRc4hPwsCVxrtHA7LBrk9TJh2cP__Cf3-YPpJbQaU?type=png)](https://mermaid.live/edit#pako:eNo1j08LwjAMxb9KyUEcbIh_Tj0Ijl096bGXuGSuuLbStUwZ--526nLJ-yWB9zJC7YhBQtO5oW7RB3GtlBWptuvGdcR-oy3xKxNFIcgNNvWj2C27UyZWYr9QOdNhoT7e_gozyMGwN6gpeY2zgYLQsmEFMklC_1Cg7JTuMAZ3edsaZPCRc4hPwsCVxrtHA7LBrk9TJh2cP__Cf3-YPpJbQaU)

> [!IMPORTANT]
> This doesn't create _nested_ edges. It effectively flattens your folder structure into one level, so notes in subfolders will still be added as children of the _top-level_ folder note, not as children of the notes in the subfolders.
