---
title: Example of Observable Framework (Cognet Visualization)
---

# Observable Framework example (Cognet Visualization)

This is a simple example of using Observable Framework to make a document with some visualizations in it.

We can make code cells with triple-backticks. There are two cells right below this paragraph that access the movies data and extract a list of genres. But they are invisible in the final document: cells that define variables are invisible by default.

```js
const movies = FileAttachment("./data/movies.json").json();
```

```js
const genres = _.chain(movies)
  .map('Major_Genre')
  .uniq()
  .filter()
  .sort()
  .value();
```

Cells that just refer to values are displayed by default. For instance, here are the genres extracted from the data:

```js
genres
```

There are other ways to control what shows up in the document; see [the docs](https://observablehq.com/framework/javascript) for more on that.

## The chart

Below here is a cell that draws a chart with the Vega-Lite API. (Observable Framework makes Vega-Lite available as `vl` automatically.)

```js
let moviesFiltered = movies;
if (genreFilter !== "All") {
  moviesFiltered = moviesFiltered.filter(d => d.Major_Genre === genreFilter);
}

const brush = vl.selectInterval()
  .encodings('x'); // limit selection to x-axis (year) values

// dynamic query histogram
const years = vl.markBar({width: 4})
  .data(moviesFiltered)
  .params(brush)
  .encode(
    vl.x().year('Release_Date').title('Films by Release Year'),
    vl.y().count().title(null)
  )
  .width(600)
  .height(50);

// ratings scatter plot
const ratings = vl.markCircle()
  .data(moviesFiltered)
  .encode(
    vl.x().fieldQ('Rotten_Tomatoes_Rating'),
    vl.y().fieldQ('IMDB_Rating'),
    vl.tooltip().fieldN('Title'),
    vl.opacity().if(brush, vl.value(0.75)).value(0.05)
  )
  .width(600)
  .height(400);
```

```js
vl.vconcat(years, ratings).spacing(5).render()
```

We put the line of code that constructs the chart in its own cell so it would be displayed automatically. (You can also use the `display` function.)

## The control

That code above refers to a variable `genreFilter`. We'll define that here.

```js
const genreFilter = view(Inputs.select(["All", ...genres], {label: "Genre"}));
```

Naturally, changing that filter will cause the chart to refresh too.

## More

These are the basics. I think you can get pretty far with just this, but for more documentation & examples head to the [official website](https://observablehq.com/framework/). Thanks!
