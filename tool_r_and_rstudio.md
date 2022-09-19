## Overview & Key Links

[RStudio](https://www.rstudio.com) (the company) maintains the product [RStudio](https://www.rstudio.com/products/rstudio/), an IDE for R.  I typically use RStudio Desktop, which is FOSS
  - Note, RStudio the company will be announcing a rename soon to "Posit"

Where to download & install R: https://cran.r-project.org/
---

## My Favorite R Packages / Tools

- [tidyverse](https://www.tidyverse.org/): Collection of packages (that itself can be installed as a package) designed for data science.  All packages share an underlying design philosophy, grammar, and data structures
  - dplyr
  - ggplot2
  - tibble
  - readr
  - tidyr
  - purrr

- Task: Working with Data from the Web
  - [`httr`](https://httr.r-lib.org/): Work with URLs, API calls, and HTTP
  - [`rvest`](https://rvest.tidyverse.org/): rvest helps you scrape (or harvest) data from web pages. It is designed to work with magrittr to make it easy to express common web scraping tasks, inspired by libraries like beautiful soup and RoboBrowser.

- Task: Reading Files
  - Excel: Package `readxl` ([webinar link](https://github.com/rstudio/webinars/tree/master/36-readxl))
  - CSV: `readr::read_csv`
    - I typically do a dummy read of the file, then get the col_types attribute, and lock that in as the expected "schema" and edit data types as needed

- Task: Exploratory Data Analysis
  - ["Exploratory Data Analysis" chapter from R For Data Science](https://r4ds.had.co.nz/exploratory-data-analysis.html)
  - [`GGally::ggpairs`](https://www.rdocumentation.org/packages/GGally/versions/1.5.0/topics/ggpairs)

    ```R
    library(GGpairs)
    data(flea)
    ggpairs(flea, columns = 2:4, ggplot2::aes(color=species))
    ```
    ![](https://github.com/bbrewington/data-tools/blob/main/wiki-assets/ggpairs_example1.png)
  - [`visdat`](https://cran.r-project.org/web/packages/visdat/vignettes/using_visdat.html): View visual representation of entire data frame at once, highlighting data types and missing data via color

    ```R
    library(visdat)
    data(typical_data)
    vis_dat(typical_data, sort_type = FALSE)
    ```
    ![](https://github.com/bbrewington/data-tools/blob/main/wiki-assets/visdat.png)
  - [`skimr`](https://cran.r-project.org/web/packages/skimr/vignettes/skimr.html): simple to use summary function that can be used with pipes and displays nicely in the console (with cool little sparkline histograms)

- Task: Building Linear Models
  - See page in this wiki, "Data-Analysis: How to Interpret Regression Summary Plots (in R)" ([link](https://github.com/bbrewington/data-tools/wiki/Data-Analysis:-How-to-Interpret-Regression-Summary-Plots-(in-R)))
