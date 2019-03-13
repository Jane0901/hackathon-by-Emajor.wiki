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