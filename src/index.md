```js
const langs_matrix = FileAttachment("./data/langs_matrix.csv").csv({typed: true});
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
const numberFilter = view(Inputs.range([3000, 10000], {step: 1, label: "Number of languages to include", value: 50}));
const width = Generators.width(document.querySelector("main"));
```


```html
<div id="container"></div>
```



```js
    import {require} from "npm:d3-require";
    // Require Highcharts
    const Highcharts = await require('highcharts');

    // Load the modules
    await require('highcharts/modules/networkgraph');
    await require('highcharts/modules/exporting');
    await require('highcharts/modules/accessibility');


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

    function findUpperTriangleValues(matrix, threshold) {
            var results = [];

            if (!Array.isArray(matrix[0])) {
                console.error("First row is not an array:", matrix[0]);
                return results;
            }

            const rowNames = matrix.slice(1).map(row => row[0]);
            const colNames = matrix[0].slice(1);

            for (let i = 1; i < matrix.length; i++) {
                for (let j = i + 1; j < matrix[i].length; j++) {
                    if (matrix[i][j] > threshold) {
                        results.push([matrix[i][0], matrix[0][j]]);
                    }
                }
            }

            return results;
        }

    const results = findUpperTriangleValues(convertObjectsToArray(langs_matrix), numberFilter);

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
            text: 'A Force-Directed Network Graph',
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
