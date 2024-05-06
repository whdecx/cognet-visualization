---
title: Cognet Visualization
---

# Cognet Visualization

<!-- File  -->
```js
    const langs_matrix = FileAttachment("./data/langs_matrix.csv").csv({typed: true});
```

<!-- ```js
    langs_matrix
``` -->

```js
// Create filter and display the input box
const language = _.chain(langs_matrix)
  .map('Language')
  .uniq()
  .filter()
  .sort()
  .value();

const languageFilter = view(Inputs.select(["English",...language], {label: "Main language"}));
const numberFilter = view(Inputs.range([1, 150], {step: 1, label: "Number of languages to include", value: 50}));
```

<!-- ```js
languageFilter
``` -->

```js
    let sorted_langs_matrix = [...langs_matrix]
    // Sort data by 'amount' in descending order and take the top 50
    sorted_langs_matrix = sorted_langs_matrix.sort((a, b) => b[languageFilter] - a[languageFilter]).filter(item => item.language !== languageFilter).splice(0,numberFilter);
```

<!-- ```js
sorted_langs_matrix
``` -->

```js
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
```
