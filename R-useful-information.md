This wiki is intended to compile knowledge and experience around using R software environment.

### Useful shortcuts

- Find in files: `Ctrl + Shift + F`
- Insert assignment operator (`<-`): `Alt + -`
- Show all shortcuts: `Alt + Shift + K`
- Reload package:` Cmd + Shift + L`
- Navigate to: `Ctrl + .`
- Generate Doc: ` Ctrl + Shift + D`
- Run unit tests: `Ctrl + Shift + T`
- Navigate to implementation: `Mouse over + F2` or `CTRL + Mouse Click`
- Un-/Comment line/selection: `Ctrl + Shift + C`
- Select all occurrences of the selected variable: `CTRL + SHIFT + ALT + M`
- Cursor-Select multiple lines: `Ctrl + Alt + Up/Down`

### Profiling with R-Studio
Profiling of code can be done within R-Studio with the package `profvis`, a descirption of the process is given [here](https://support.rstudio.com/hc/en-us/articles/218221837-Profiling-with-RStudio). In short, pass the code to be profiled as argument to the function `profvis`:

```
profvis({
  data(diamonds, package = "ggplot2")

  plot(price ~ carat, data = diamonds)
  m <- lm(price ~ carat, data = diamonds)
  abline(m, col = "red")
})
```