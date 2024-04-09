## Views

Once you've built the graph, you can view it in various ways.

### Page View

The Page View appears at the top of the current note. It shows _multiple_ subviews: Trail View, and Previous/Next View.

#### Trail View

The Trail View shows all paths going _up_ from the current note.

##### Trail View Settings

- **Enable**: Show/hide the Trail View at the top of your notes.
- **Format**: Show the results in a Path/Grid format (the underlying data is still the same).
- **Path Selection**: Show all paths, or only the shortest/longest path.
- **Depth**: A maximum _depth_ of the paths. If the paths go longer than the max depth, slice them off.
- **Show Controls**: Show/hide a set of controls on top of the Trail View to change the above options.
- **No Path Message**: The message to show when there are no paths to show. Leave blank to show nothing.

#### Previous/Next View

The Previous/Next View shows the immediate `previous` and `next` neighbours of the current note.

##### Previous/Next View Settings

- **Enable**: Show/hide the Previous/Next View at the top of your notes.

#### Page View Settings

Settings common to the Page View as a whole:

- **Sticky**: Keep the Page View visible as you scroll down a note.
- **Readable Line Width**: Keep the Page View's width inline with the width of a note.

### Matrix View

The Matrix View shows up on the side of the editor, and shows the immediate neighbours of the current note (in all 5 directions).

On the right side of each link, you'll see either `(x)` or `(i)`, indicating if that edge is _explicit_ or _implied_. However over the icon to see the _source_ of real edges, and the _kind_ of implied edges (as well as the _round_ they were added in).

### Tree View

The Tree View shows up on the side of the editor, and shows all path going in a _chosen direction_ from the current note. It is similar to the [Trail View](#trail-view), but you can choose which direction to traverse.

#### Tree View Settings

- **Default Direction**: Choose the default direction to traverse in the Tree View.

### Codeblocks

Breadcrumbs adds a new codeblock language, `breadcrumbs`. Currently, this can be used to render a tree of all paths in a given direction from the current note (similar to the [Tree View](#tree-view)), or a [mermaid](https://mermaid.js.org) graph of the same data. The basic syntax is:

```yaml
type: tree
dir: down
depth: 0-3
sort: basename desc
```

The above example would render a markdown list of all paths going _down_ from the current note, up to a depth of 3, sorted by the basename of the notes, in descending order.

#### Fields

The following fields can be added to the codeblock to customise the output. Optional fields are marked with a `?`, and their default values are shown in `(parentheses)`.

##### `type`

Type: `type?: (tree) | mermaid`

How to visualise the results.

##### `dir`

Type: `dir?: up | (down) | same | prev | next`

Filter edges by a given direction

##### `fields`

Type: `fields?: string`

Filter edges by a list of fields (comma-separated)

##### `title`

Type: `title?: string`

Add a title above the codeblock

##### `depth`

Type: `depth?: <number>-<number>`

Filter edges by a depth range. For example:

- `1-3` would show all paths between 1 and 3 levels deep.
- `3-` would show all paths 3 levels deep and deeper.
- `-3` would show all paths 3 levels deep and shallower.

By default, all depths are shown.

##### `flat`

Type: `flat?: true | (false)`

Flatten the nested results into a flat list.

##### `dataview-from`

Type: `dataview-from?: string`

Filter edges by a [Dataview](http://blacksmithgu.github.io/obsidian-dataview/) query.

##### `sort`

Type: `sort?: <field> (asc) | desc`

Used to sort the results. The available fields are:

- `basename` sorts by the basename of the note.
- `path` sorts by the full path of the note.
- `field` sorts by the field value of the note.
- `explicit` sorts by the explicitness of the edge.
  - Uses `source` as a tiebreaker for explicit edges, and `implied_kind` for implied edges.

There are more complex sort fields as well:

- `neighbour-field:<field>` sort by the _path_ of the first neighbour of the note in the given `<field>`.
  - Useful for sorting by the `next` neighbour.

##### `show-attributes`

Type: `show-attributes?: string[]`

Show specific attributes about each item in the tree/mermaid-chart. Give a comma-separated list of values. Options include:

- `hierarchy_i`: Which hierarchy the edge is from.
- `dir`: The direction of the edge.
- `field`: The field of the edge.
- `explicit`: Whether the edge is explicit or implied.
- `source`: The [source](#explicit-edge-sources) of the edge.
- `implied_kind`: The kind of [implied relation](#implied-relationships) the edge is.
- `round`: The round the implied edge was added in.

##### `mermaid-direction`

Type: `mermaid-direction?: LR | RL | TB | BT`

The direction of the mermaid graph (if `type: mermaid`). If you don't give a value, Breadcrumbs will choose one based on the `dir` field.

##### `mermaid-renderer`

Type: `mermaid-renderer?: (dagre) | elk`

The renderer to use for the mermaid graph.

- `dagre` is the default renderer, and is more stable.
- `elk` is more experimental, but can handle larger graphs.

### View Settings

Settings common to **all** Views:

- **Note Display Options**: Decide how to present a note path. Toggle the Folder, Extension, and Alias on/off (customisable per-view).
