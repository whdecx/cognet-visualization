---
title: A3 Cognet Visualization

---

# Comparison Bar Chart

#### Description
This visualization allows a user to compare languages based on the number of shared cognates.
The cognates were determined algorithmically as detailed in the [ACL CogNet paper](https://aclanthology.org/P19-1302.pdf). 

#### Instructions
1. Select a language from the list that you would like to investigate.
2. Select the number of languages you would like to be included in the visualization.
3. The chart will display languages ranked in order of most shared cognates to least shared cognates.
4. Move the cursor over the bars to display detailed information.

```html
<style>p { max-width: none; }</style>
```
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
const width = Generators.width(document.querySelector("main"));
```

<!-- ```js
languageFilter
``` -->

```js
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
    console.log(calculation);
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
      .height(300) // Set chart height
    .render()
```

#### Write-Up
In our project, we explored the relations between different languages through the number of their cognate words utilizing data from the CogNet Database. This database consists of a list of “concepts” that are mapped to sets of cognate words across 338 different languages. To prepare this data for our use in this project we processed all concepts and their associated lists of cognates to construct a symmetric adjacency matrix where the value of entry [i,j] corresponds to the number of concepts that have cognates in both languages i and j. We decided that it might be interesting to explore how close a specific language is related to others through interaction in this project. We wanted to create an interactive visualization where you could select a language and see how closely related (in terms of cognates) it was with other languages. We first considered just displaying a rank-ordered list of the languages where those that were first shared the greatest number of cognates with the language of interest. We thought that this idea could be interesting, but wanted to create a visualization that communicated more information about these relationships because a lot of insight can be lost when it is all boiled down to solely a rank. We then decided to make a bar plot where each bar was a distinct language whose height corresponded to the number of shared concepts with the language of interest. We thought that such a visualization could convey more quantitative information about the relationships between the languages and provide more context for the ranking. We decided to arrange the bars such that they would appear in descending order which added to visual appeal and made comparison of different language relationships easier. We also added an option to select how many languages to display in order to give users the option to focus on the most similar languages and not be distracted by bars for the other 337 languages.


We first met to discuss the CogNet database and how we could explore the data with different visualizations and decided to explore how closely languages are related to others through interaction. We then began the process of obtaining and preparing the data for our purposes in this assignment before starting to create the visualization. We created our visualization with the Observable Framework and then published it through Gitlab. We cooperated and discussed each component as a group, but our the primary division of tasks was as follows:

- Cameron - Data Acquisition and Preparation
- Xun - Data Visualization
- Kellen - Visualization Publishing and Writing

Overall, we spent around 12 hours on this assignment and the most time consuming aspect ended up being preparation of the data for use in our visualization 

