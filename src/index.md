
```js
const langs_matrix = FileAttachment("./data/langs_matrix.csv").csv({typed: false});
const threshold = view(Inputs.range([700, 10000], {step: 1, label: "Number of languages to include", value: 3000}));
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
let node_index_to_sum = new Array(node_names_arr.length).fill(0);

for (let i = 1; i < matrix.length; i++) {
    for (let j = i + 1; j < matrix[i].length; j++) {
        if (matrix[i][j] > threshold) {
            let source_index = node_names_arr.indexOf(matrix[i][0]);
            let target_index = node_names_arr.indexOf(matrix[0][j]);
            link_in_use.push({'source': source_index, 'target': target_index, 'value': matrix[i][j]});
            node_index_to_sum[source_index] += matrix[i][j];
            node_index_to_sum[target_index] += matrix[i][j];
        }
    }
}

for (let i = 0; i < node_names_arr.length; i++) {
    node_in_use.push({'name': node_names_arr[i], 'index': i, 'group': 0, 'sum': node_index_to_sum[i]})
}

let max_sum = Math.max(...node_index_to_sum);
console.log(max_sum);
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
    .force("link", d3.forceLink(links).id(d => d.index).distance(100))
    .force("charge", d3.forceManyBody().strength(-200))
    .force("x", d3.forceX())
    .force("y", d3.forceY())
    .force("collide", d3.forceCollide((d) => compute_radius(d.sum)));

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
    .attr("stroke-width", d => 1);

const node = svg.append("g")
    .attr("stroke", "#fff")
    .attr("stroke-width", 1.5)
    .selectAll("circle")
    .data(nodes)
    .join("circle")
    .attr("r", d => compute_radius(d.sum))
    .attr("fill", d => color(d.group));

node.append("title")
    .text(d => d.name);

// Add labels for each node.
const labels = svg.append("g")
    .selectAll("text")
    .data(nodes)
    .join("text")
    .attr("x", d => d.x)
    .attr("y", d=> d.y)
    .attr("text-anchor", "middle")
    .attr("dy", '-2em') // Vertical alignment
    .style("font-size", "11px")
    .style("fill", "black")
    .style("font-weight", "bolder")
    .style("font-family", "Arial, sans-serif")
    .attr("stroke", "white")
    .attr("stroke-width", 0.5) 
    .text(d => d.name);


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

    labels
        .attr("x", d => d.x)
        .attr("y", d => d.y);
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

// Formula to compute radius of a node.
function compute_radius(input){
    return Math.max(5, Math.log(input)/15);
}

// Formula for computing stroke width of a link.
function compute_stroke_width(input){
    return Math.max(1, Math.log(input)/15);
}

display(svg.node());
```
