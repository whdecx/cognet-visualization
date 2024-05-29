
# Cognet Visualization

#### Description
This visualization allows a user to compare languages based on the number of shared cognates. A cognate is a word having the same linguistic derivation as another; from the same original word or root (e.g., English is, German ist, Latin est, from Indo-European esti ).
The cognates were determined algorithmically as detailed in the [ACL CogNet paper](https://aclanthology.org/P19-1302.pdf). 

#### Instructions
1. Select a cognate count threshold
2. The force directed graph will display languages with connections between languages that meet the cognate threshold
3. Click on a language on the graph to select it. All connected languages will be highlighted
4. The bar chart will display languages ranked in order of most shared cognates to least shared cognates.
```js
import {Mutable} from "npm:@observablehq/stdlib";

const langs_matrix = FileAttachment("./data/langs_matrix.csv").csv({typed: false});
const threshold = view(Inputs.range([700, 10000], {step: 1, label: "Threshold", value: 3000}));
// const numberFilter = view(Inputs.range([1, 150], {step: 1, label: "Number of languages to include", value: 50}));

const languageFilter = Mutable("English");
const changeTo = (name) => languageFilter.value = name;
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
let node_index_to_count = new Array(node_names_arr.length).fill(0);
let node_index_to_neighbor_indices = [];


// Populate the array with new Set objects
for (let i = 0; i < node_names_arr.length; i++) {
    node_index_to_neighbor_indices[i] = new Set();
}

for (let i = 1; i < matrix.length; i++) {
    for (let j = i + 1; j < matrix[i].length; j++) {
        if (matrix[i][j] > threshold) {
            let source_index = node_names_arr.indexOf(matrix[i][0]);
            let target_index = node_names_arr.indexOf(matrix[0][j]);
            link_in_use.push({'source': source_index, 'target': target_index, 'value': matrix[i][j]});
            node_index_to_sum[source_index] += matrix[i][j];
            node_index_to_sum[target_index] += matrix[i][j];
            node_index_to_count[source_index] += 1;
            node_index_to_count[target_index] += 1;
            node_index_to_neighbor_indices[source_index].add(target_index);
            node_index_to_neighbor_indices[target_index].add(source_index);
        }
    }
}

for (let i = 0; i < node_names_arr.length; i++) {
    node_in_use.push({'name': node_names_arr[i], 'index': i, 'group': 'C', 'sum': node_index_to_sum[i], 'neighbors': Array.from(node_index_to_neighbor_indices[i])});
}

let max_sum = Math.max(...node_index_to_sum);
// console.log(node_in_use);
```


```js
import * as d3 from "npm:d3";
import forceBoundary from "npm:d3-force-boundary";

// Specify the dimensions of the chart.
const width = 1000;
const height = 650;


// Specify the color scale.
const color = d3.scaleOrdinal(d3.schemeAccent);
const uniform_color_scheme = d3.schemePaired[0];

// The force simulation mutates links and nodes, so create a copy
// so that re-evaluating this cell produces the same result.
const links = link_in_use.map(d => ({...d}));
const nodes = node_in_use.map(d => ({...d}));

const boundary_offset = 30;
// Create a simulation with several forces.
const simulation = d3.forceSimulation(nodes)
    .force("link", d3.forceLink(links).id(d => d.index).distance(100))
    .force("charge", d3.forceManyBody().strength(-300))
    // .force("x", d3.forceX())
    // .force("y", d3.forceY())
    .force("collide", d3.forceCollide((d) => compute_radius(d.sum)))
    .force("boundary", forceBoundary(- width/2 + boundary_offset, -height/2 + boundary_offset, width/2 - boundary_offset, height/2 - boundary_offset))

// Create the SVG container.
const svg = d3.create("svg")
    .attr("width", width)
    .attr("height", height)
    .attr("viewBox", [-width / 2, -height / 2, width, height])
    .attr("style", "max-width: 100%; height: auto;");

// Add a line for each link, and a circle for each node.
const link = svg.append("g")
    .attr("stroke", "#ccc")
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
    .attr("fill", d => uniform_color_scheme)
    .attr("id", d => '${d.index}')
    .on("click", handleNodeClick);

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
    .attr("dy", '-1em') // Vertical alignment
    .style("font-size", "15px")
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

function handleNodeClick(event, d) {
    // For some reason if statements dont work well here.
    d.selected = !d.selected;
    d3.selectAll("circle").style("fill", d => uniform_color_scheme);
    node.data().forEach(dp => dp === d? null:dp.selected = false);
    d.selected ? svg.selectAll("circle").filter((dp, i) => d.neighbors.includes(i)).style("fill", "yellow"):null;
    d3.select(this).style("fill", d.selected? "red": d => uniform_color_scheme);
    d.selected? changeTo(d.name): changeTo("English");
}

display(svg.node());
```

```js
    let numberFilter =  node_index_to_count[node_names_arr.indexOf(languageFilter)];
    let sorted_langs_matrix = [...langs_matrix]
    // Sort data by 'amount' in descending order and take the top 50 and take out its own
    // Create a copy of the array to avoid mutating the original
    const sortedFilteredLangs = sorted_langs_matrix.slice()
    .sort((a, b) => {
        // Ensure the keys exist and are numbers
        const valA = Number(a[languageFilter]);
        const valB = Number(b[languageFilter]);
        return valB - valA;
    })
    .filter(item => item['Language'] !== languageFilter)
    .slice(0, numberFilter);
```

```js
    let calculation = `datum['${languageFilter}']/datum.total * 100`;
    // console.log(calculation);
```

```js
    vl.markBar({ tooltip: true }) // Make a bar chart
      .data(sortedFilteredLangs)
      .title("How many cognates does it share with " + languageFilter + "?")
      .transform([
          {
            "joinaggregate": [{
               "op": "sum",
               "field": languageFilter,
               "as": "total"
            }]
          },
          {
            "calculate":calculation,
            "as": "ratio"
          }])
      .encode(
        vl.y().fieldQ(languageFilter).title("Number of cognates"),
        vl.x().fieldO("Language").sort("-y").axis({labelAngle: -45}).title("Language (Descending order)"),
        vl.color({"legend":null ,"field":"ratio", "type": "quantitative", "sort":"y", "scale":{"type": "linear","scheme":{"name":"purples", "extent":[0.5, 1]}}}),
        vl.tooltip(['Language', {"field":languageFilter, "type": "quantitative", "title": "Number of cognates"}, {"field":"ratio", "type": "quantitative", "title": "Percent of the total(Current Chart)"}]),
      ).width(width) // Set chart width to vary with the webpage size
      .height(100) // Set chart height
    .render()
```
