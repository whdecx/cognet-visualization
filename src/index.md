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

const languageFilter = view(Inputs.select(["English",...language], {label: "Language choice"}));
```

```js
languageFilter
```

```js
    let sorted_langs_matrix = [...langs_matrix]
    // Sort data by 'amount' in descending order and take the top 50
   sorted_langs_matrix = sorted_langs_matrix.sort((a, b) => b[languageFilter] - a[languageFilter]).filter(item => item.language !== languageFilter).splice(0,50);
```

```js
sorted_langs_matrix
```

```js
    vl.markBar() // Make a bar chart
      .data(sorted_langs_matrix)
      .encode(
        vl.y().fieldQ(languageFilter),
        vl.x().fieldO("Language").sort("-y").axis({labelAngle: -45}),
      ).width(600) // Set chart width
      .height(300) // Set chart height
    .render()
```
