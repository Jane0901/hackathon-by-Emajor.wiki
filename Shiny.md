- [Function reference](http://shiny.rstudio.com/reference/shiny/1.2.0/)

> 只要看UI Layout、UI Inputs、UI Output、Rendering functions這幾個即可。以下為常見的幾個

R Function | Input Type
---|---
selectInput | A box with choices to select from
sliderInput | A slider bar
radioButtons | A set of radio buttons
textInput | A field to enter text
checkboxInput | A single check box
dateInput | A calendar to aid date selection
dateRangeInput | A pair of calendars for selecting a date range
fileInput | A file upload control wizard
---|---
renderPlot | R graphics output
renderPrint | R printed output
renderTable | Data frame, matrix, other table like structures
renderText  | Character vectors





- [Shiny offical gallery](http://shiny.rstudio.com/gallery/)

- [shinythemes](https://rstudio.github.io/shinythemes/)

- [Some good Shiny sample by Dean Attali](https://deanattali.com/shiny/)

- [Application layout guide (OFFICIAL)](http://shiny.rstudio.com/articles/layout-guide.html)

- `shinyapp(ui, server, options = list(height = 500))`

>  For the widget size and layout to work well in all of these contexts, we recommend that the total height of the widget is no larger than 500 pixels. This is not a hard and fast rule, but HTML5 slides can typically only display content less than 500px in height, so if you want your widget to be usable within presentations, this is a good guideline to follow.

- Add a image in to the Shiny app.

1. Open a folder named `www` under the same directory with `app.R`
2. put the img in the `www` folder
3. use `img(src = "imagename.png")` in the suitable place in the UI panel to add the image.


---

### If neccssary

[debugging for Shiny](http://shiny.rstudio.com/articles/debugging.html)

[bootswatch](https://bootswatch.com)

Bootstrap themes are typically specified using a single CSS source file (although it’s possible for them to have associated images, css, or fonts as well). If you’ve saved a theme at the location `www/bootstrap.css` **within your application directory** then you would link it in using this code:

`ui <- fluidPage(theme = "bootstrap.css", titlePanel("My Application")`