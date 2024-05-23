---
title: Cognet Visualization
---
# Cognet Visualization Network Graph

#### Description

This visualization allows a user to compare languages based on the number of shared cognates.
The cognates were determined algorithmically as detailed in the [ACL CogNet paper](https://aclanthology.org/P19-1302.pdf).

#### Instructions

1. Select a cognate threshold.
2. The chart will display connections between languages that meet the minumum cognate requirement.

```html
<style>p { max-width: none; }</style>
```


<!-- File  -->

```js
    const langs_matrix = FileAttachment("./data/langs_matrix.csv").csv({typed: true});
```

```js
   <script src="https://code.highcharts.com/highcharts.js"></script>
```

```js
// Create filter and display the input box
// const language = _.chain(langs_matrix)
//   .map('Language')
//   .uniq()
//   .filter()
//   .sort()
//   .value();

// const languageFilter = view(Inputs.select(["English",...language], {label: "Main language"}));
const numberFilter = view(Inputs.range([1, 40000], {step: 1, label: "Minimum number of cognates required for a connection", value: 1000}));
```

<!-- ```js
languageFilter
``` -->

```js
function findUpperTriangleValues(matrix, threshold) {
    const results = [];

    // Check if the first row and first column are arrays
    if (!Array.isArray(matrix[0])) {
        console.error("First row is not an array:", matrix[0]);
        return results;
    }

    // Extract row and column names
    const rowNames = matrix.slice(1).map(row => row[0]);
    const colNames = matrix[0].slice(1);

    // Iterate through the upper triangle of the matrix
    for (let i = 1; i < matrix.length; i++) {
        for (let j = i + 1; j < matrix[i].length; j++) {
            if (matrix[i][j] > threshold) {
                results.push([matrix[i][0], matrix[0][j]]);
            }
        }
    }

    return results;
}

const results = findUpperTriangleValues(langs_matrix, numberFilter);
```

```html
<!-- <script src="https://code.highcharts.com/highcharts.js"></script>
<script src="https://code.highcharts.com/modules/networkgraph.js"></script>
<script src="https://code.highcharts.com/modules/exporting.js"></script>
<script src="https://code.highcharts.com/modules/accessibility.js"></script> -->

<figure class="highcharts-figure">
    <div id="container"></div>
    <p class="highcharts-description">
        This force directed graph shows an example of a network graph, where
        the nodes represent languages.
        The nodes can be dragged around and will be repositioned dynamically.
        Network graphs are typically used to show relations in data. In this
        case, we are showing a relational structure.
    </p>
</figure>
```
#### Disclaimer

Our prototype is not yet functional; however, we hope to produce a visualization similar to what is shown below:

```js
example = FileAttachment("./data/1000003431.png").image()
 ```
 
```js

// Add the nodes option through an event call. We want to start with the parent
// item and apply separate colors to each child element, then the same color to
// grandchildren.

import * as Highcharts from 'highcharts';
import more from 'highcharts/highcharts-more';
more(Highcharts);

Highcharts.chart('container', {
    chart: {
        type: 'networkgraph',
        height: '100%'
    },
    title: {
        text: 'Language Tree',
        align: 'left'
    },
    subtitle: {
        text: 'A Force-Directed Network Graph in Highcharts',
        align: 'left'
    },
    plotOptions: {
        networkgraph: {
            keys: ['from', 'to'],
            layoutAlgorithm: {
                enableSimulation: true,
                friction: -0.9
            }
        }
    },
    series: [{
        accessibility: {
            enabled: false
        },
        dataLabels: {
            enabled: true,
            linkFormat: '',
            style: {
                fontSize: '0.8em',
                fontWeight: 'normal'
            }
        },
        id: 'lang-tree',
        data: results
    }]
});
```

<!-- ```js
sorted_langs_matrix
``` -->

<!-- ```js
    vl.markBar({ tooltip: true }) // Make a bar chart
      .data(sorted_langs_matrix)
      .title("How many cognates does it share with " + languageFilter + "?")
      .encode(
        vl.y().fieldQ(languageFilter).title("Number of cognates"),
        vl.x().fieldO("Language").sort("-y").axis({labelAngle: -45}).title("Language (Descending order)"),
        vl.tooltip(['Language', languageFilter]),
      ).width(700 + 5 * numberFilter) // Set chart width to vary with the webpage size
      .height(300) // Set chart height
    .render()
``` -->


