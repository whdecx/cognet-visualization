
```js
const langs_matrix = FileAttachment("./data/langs_matrix.csv").csv({typed: false});
const threshold = view(Inputs.range([10, 10000], {step: 1, label: "Number of languages to include", value: 3000}));
```

```js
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

let node_in_use = [];
let link_in_use = [];
let node_names = new Set();
let matrix = convertObjectsToArray(langs_matrix);
// console.log(matrix);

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
    node_in_use.push({'name': node_names_arr[i], 'index': i, 'group': 0})
}

// console.log(node_in_use);
// console.log(link_in_use);
```


```js
import * as d3 from "npm:d3";

// Specify the dimensions of the chart.
const width = 1000;
const height = 800;


// Specify the color scale.
const color = d3.scaleOrdinal(d3.schemeCategory10);

// The force simulation mutates links and nodes, so create a copy
// so that re-evaluating this cell produces the same result.
const links = link_in_use.map(d => ({...d}));
const nodes = node_in_use.map(d => ({...d}));


// Create a simulation with several forces.
const simulation = d3.forceSimulation(nodes)
    .force("link", d3.forceLink(links).id(d => d.index))
    .force("charge", d3.forceManyBody())
    .force("x", d3.forceX())
    .force("y", d3.forceY());

// Create the SVG container.
const svg = d3.create("svg")
    .attr("width", width)
    .attr("height", height)
    .attr("viewBox", [-width / 2, -height / 2, width, height])
    .attr("style", "max-width: 100%; height: auto;");

// Add a line for each link, and a circle for each node.
const link = svg.append("g")
    .attr("stroke", "#999")
    .attr("stroke-opacity", 0.6)
    .selectAll("line")
    .data(links)
    .join("line")
    .attr("stroke-width", 1);

const node = svg.append("g")
    .attr("stroke", "#fff")
    .attr("stroke-width", 1.5)
    .selectAll("circle")
    .data(nodes)
    .join("circle")
    .attr("r", 5)
    .attr("fill", d => color(d.group));

node.append("title")
    .text(d => d.id);

// Add a drag behavior.
node.call(d3.drag()
        .on("start", dragstarted)
        .on("drag", dragged)
        .on("end", dragended));

// Set the position attributes of links and nodes each time the simulation ticks.
simulation.on("tick", () => {
    link
        .attr("x1", d => d.source.x)
        .attr("y1", d => d.source.y)
        .attr("x2", d => d.target.x)
        .attr("y2", d => d.target.y);

    node
        .attr("cx", d => d.x)
        .attr("cy", d => d.y);
});

// Reheat the simulation when drag starts, and fix the subject position.
function dragstarted(event) {
    if (!event.active) simulation.alphaTarget(0.3).restart();
    event.subject.fx = event.subject.x;
    event.subject.fy = event.subject.y;
}

// Update the subject (dragged node) position during drag.
function dragged(event) {
    event.subject.fx = event.x;
    event.subject.fy = event.y;
}

// Restore the target alpha so the simulation cools after dragging ends.
// Unfix the subject position now that it’s no longer being dragged.
function dragended(event) {
    if (!event.active) simulation.alphaTarget(0);
    event.subject.fx = null;
    event.subject.fy = null;
}

display(svg.node());
```
