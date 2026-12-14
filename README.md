# R, Not the Best Practices

A practical, hands-on guide to learning R, SQL, data visualization, and interactive dashboards using real-world NYC vehicle and crash datasets.

## Live Book

Read the book online via GitHub Pages: [https://nvoevodin.github.io/R_Not_the_Best_Practices/](https://nvoevodin.github.io/R_Not_the_Best_Practices/)

## Chapters

1. **Literature & Setup** — Installing R, RStudio, and getting oriented
2. **Application** — Working with real-world datasets (NYC TLC & NYPD crash data)
3. **Method** — Data wrangling, SQL integration, and cleaning
4. **Summary** — Exploratory data analysis and visualization
5. **Maps** — Interactive geospatial visualization with Leaflet
6. **Flexdashboard** — Building static and interactive dashboards
7. **Shiny** — Creating interactive web applications in R
8. **Final Thoughts** — Next steps and resources
9. **References**

## Building Locally

```r
bookdown::render_book("index.Rmd", "bookdown::gitbook")
```

The rendered HTML output is written to `docs/`.
