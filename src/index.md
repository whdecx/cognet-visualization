```js
const langs_matrix = FileAttachment("./data/langs_matrix.csv").csv({typed: false});
```

```js
// Create filter and display the input box
const language = _.chain(langs_matrix)
  .map('Language')
  .uniq()
  .filter()
  .sort()
  .value();

const languageFilter = view(Inputs.select(["English",...language], {label: "Main language"}));
const threshold = view(Inputs.range([3000, 10000], {step: 1, label: "Number of languages to include", value: 3000}));
const width = Generators.width(document.querySelector("main"));
```


```html
<div id="vis"></div>
```



```js
import embed from "npm:vega-embed";
import * as vega from "npm:vega";


const spec = {
  "$schema": "https://vega.github.io/schema/vega/v5.json",
  "description": "A node-link diagram with force-directed layout, depicting character co-occurrence in the novel Les Misérables.",
  "width": 800,
  "height": 800,
  "padding": 0,
  "autosize": "none",
  // This is a workaround to trigger view changes.
  "threshold": threshold,

  "signals": [
    { "name": "cx", "update": "width / 2" },
    { "name": "cy", "update": "height / 2" },
    { "name": "nodeRadius", "value": 8,
      "bind": {"input": "range", "min": 1, "max": 50, "step": 1} },
    { "name": "nodeCharge", "value": -30,
      "bind": {"input": "range", "min":-100, "max": 10, "step": 1} },
    { "name": "linkDistance", "value": 30,
      "bind": {"input": "range", "min": 5, "max": 100, "step": 1} },
    { "name": "static", "value": true,
      "bind": {"input": "checkbox"} },
    {
      "description": "State variable for active node fix status.",
      "name": "fix", "value": false,
      "on": [
        {
          "events": "symbol:pointerout[!event.buttons], window:pointerup",
          "update": "false"
        },
        {
          "events": "symbol:pointerover",
          "update": "fix || true"
        },
        {
          "events": "[symbol:pointerdown, window:pointerup] > window:pointermove!",
          "update": "xy()",
          "force": true
        }
      ]
    },
    {
      "description": "Graph node most recently interacted with.",
      "name": "node", "value": null,
      "on": [
        {
          "events": "symbol:pointerover",
          "update": "fix === true ? item() : node"
        }
      ]
    },
    {
      "description": "Flag to restart Force simulation upon data changes.",
      "name": "restart", "value": false,
      "on": [
        {"events": {"signal": "fix"}, "update": "fix && fix.length"}
      ]
    }
  ],

  "data": [
    {
      "name": "node-data",
      // "url": "https://raw.githubusercontent.com/whdecx/files/main/data/langs_matrix_3000.json",
      // "format": {"type": "json", "property": "nodes"}
    },
    {
      "name": "link-data",
      // "url": "https://raw.githubusercontent.com/whdecx/files/main/data/langs_matrix_3000.json",
      // "format": {"type": "json", "property": "links"}
    }
  ],

  "scales": [
    {
      "name": "color",
      "type": "ordinal",
      "domain": {"data": "node-data", "field": "group"},
      "range": {"scheme": "category20c"}
    }
  ],

  "marks": [
    {
      "name": "nodes",
      "type": "symbol",
      "zindex": 1,

      "from": {"data": "node-data"},
      "on": [
        {
          "trigger": "fix",
          "modify": "node",
          "values": "fix === true ? {fx: node.x, fy: node.y} : {fx: fix[0], fy: fix[1]}"
        },
        {
          "trigger": "!fix",
          "modify": "node", "values": "{fx: null, fy: null}"
        }
      ],

      "encode": {
        "enter": {
          "fill": {"scale": "color", "field": "group"},
          "stroke": {"value": "white"}
        },
        "update": {
          "size": {"signal": "2 * nodeRadius * nodeRadius"},
          "cursor": {"value": "pointer"}
        }
      },

      "transform": [
        {
          "type": "force",
          "iterations": 300,
          "restart": {"signal": "restart"},
          "static": {"signal": "static"},
          "signal": "force",
          "forces": [            
            {
              "force": "center",
              "x": {
                  "signal": "cx"
              },
              "y": {
                  "signal": "cy"
              }
            },
            {"force": "collide", "radius": {"signal": "nodeRadius"}},
            {"force": "nbody", "strength": {"signal": "nodeCharge"}},
            {"force": "link", "links": "link-data", "distance": {"expr": "10 /datum.value/datum.value"}},
          ]
        }
      ]
    },
    {
      "type": "path",
      "from": {"data": "link-data"},
      "interactive": false,
      "encode": {
        "update": {
          "stroke": {"value": "#ccc"},
          "strokeWidth": {"value": 1}
        }
      },
      "transform": [
        {
          "type": "linkpath",
          "require": {"signal": "force"},
          "shape": "line",
          "sourceX": "datum.source.x", "sourceY": "datum.source.y",
          "targetX": "datum.target.x", "targetY": "datum.target.y"
        }
      ]
    }
  ]
}
// var view = new vega.View(vega.parse(spec), {
//   renderer: 'canvas',
//   container: '#vis',
//   hover: true
// });
// view.data('node-data', data["nodes"]);
// view.data('link-data', data["links"]);

function convertObjectsToArray(objects) {
    if (objects.length === 0) return [];

    // Assuming all objects have the same keys
    const keys = Object.keys(objects[0]);

    // Create an array of arrays, including the keys as the first row if desired
    const arrayOfArrays = objects.map(obj => 
        keys.map(key => obj[key])
    );

    // Optionally, prepend the keys as the first row of the array
    arrayOfArrays.unshift(keys);

    return arrayOfArrays;
}

embed('#vis', spec).then(result => {
    const view = result.view;
    console.log(view);
    let node_in_use = [];
    let link_in_use = [];
    let node_names = new Set();
    let matrix = convertObjectsToArray(langs_matrix);
    console.log(matrix);

    // Find the node names
    const rowNames = matrix.slice(1).map(row => row[0]);
    const colNames = matrix[0].slice(1);

    for (let i = 1; i < matrix.length; i++) {
        for (let j = i + 1; j < matrix[i].length; j++) {
            if (matrix[i][j] > threshold) {
                node_names.add(matrix[i][0]);
                node_names.add(matrix[0][j]);
            }
        }
    }

    let node_names_arr = Array.from(node_names);

    for (let i = 1; i < matrix.length; i++) {
        for (let j = i + 1; j < matrix[i].length; j++) {
            if (matrix[i][j] > threshold) {
              link_in_use.push({'source': node_names_arr.indexOf(matrix[i][0]), 'target': node_names_arr.indexOf(matrix[0][j]), 'value': matrix[i][j]});
            }
        }
    }

    for (let i = 0; i < node_names_arr.length; i++) {
      node_in_use.push({'name': node_names_arr[i], 'index': i, 'group': 0, 'xfocus': width/2, 'yfocus': 400})
    }
    console.log(node_in_use);


    view.data('node-data', node_in_use);
    view.data('link-data', link_in_use);
    view.run();
}).catch(console.error);

```
