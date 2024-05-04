---
title: Cognet Visualization
---

# Cognet Visualization

```js
    const langs_matrix = FileAttachment("./data/langs_matrix.csv").csv({typed: true});
```

```js
    langs_matrix
```

```js
vl.markBar()                 // Make a bar chart
  .data(langs_matrix)
  .encode(
    vl.y().count(),
    vl.x().fieldO(""),
  ).render()
```