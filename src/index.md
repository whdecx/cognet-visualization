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

const genreFilter = view(Inputs.select(["English",...language], {label: "Language choice"}));
```

```js
    // Sort data by 'amount' in descending order and take the top 50
    const sorted_langs_matrix = langs_matrix.sort((a, b) => b.genreFilter - a.genreFilter).slice(0, 50)
```

```js
    vl.markBar() // Make a bar chart
      .data(sorted_langs_matrix)
      .encode(
        vl.y().fieldQ(genreFilter),
        vl.x().fieldO("Language").sort("-y").axis({labelAngle: -45}),
      ).width(600) // Set chart width
      .height(300) // Set chart height
    .render()
```
