#------------------------------------------------------------
# cheats(): How to access help and inspect objects
#------------------------------------------------------------

#' Quick guide to accessing help and inspecting objects
#'
#' This function prints examples of how to open help files,
#' search documentation and understand the structure of objects in R.
#' @export
cheats <- function() {
  cat("
=== HELP FUNCTIONS IN R ===

Open help for a function:
  ?mean
  help(mean)

Shows the documentation for a  package e.g. tidyverse
  ?tidyverse


=== OBJECT INSPECTION ===

Inspect the internal layout of an object:
  str(my_object)

Check the type/class of an object:
  class(my_object)


=== OPERATORS IN R ===

ARITHMETIC:
  a + b     add two values
  a - b     subtract the second from the first
  a * b     multiply values
  a / b     divide
  a ^ b     exponent
  a %% b    remainder after division
  a %/% b   integer division

COMPARISON:
  a == b    equal
  a != b    not equal
  a > b     greater than
  a < b     less than
  a >= b    greater or equal
  a <= b    less or equal

LOGICAL:
  !x        logical NOT
  x & y     element-wise AND
  x && y    single AND (useful in if statements)
  x | y     element-wise OR
  x || y    single OR

ASSIGNMENT:
  x <- 1    common assignment operator
  x = 1     alternative form

OTHER USEFUL OPERATORS:
  %in%      test whether values appear in a set
  $         access a named column in a list/data frame
  %>%       pipe operator (passes results into the next function)


=== VECTORS IN R ===

CREATING VECTORS:
  c(1, 3, 5)                 combine specific values
  1:7                        sequence of integers
  seq(2, 8, by = 2)          sequence with step size
  rep(2:3, times = 4)        repeat whole vector several times
  rep(2:3, each = 3)         repeat each element

VECTOR UTILITIES:
  sort(x)                    sort values
  rev(x)                     reverse order
  table(x)                   counts of unique values
  unique(x)                  distinct values

SELECTING ELEMENTS:
  x[6]                       sixth element
  x[-6]                      everything except sixth
  x[2:6]                     range of positions
  x[-(2:6)]                  exclude a range
  x[c(2, 6)]                 specific positions
  x[x == 5]                  values equal to 5
  x[x < 5]                   values less than 5
  x[x %in% c(2, 5, 8)]       match against a set


=== MATHEMATICAL AND STATISTICAL FUNCTIONS ===

MATHEMATICS:
  log(x)                     natural logarithm
  exp(x)                     exponential
  round(x, n)                round to n decimals
  signif(x, n)               n significant digits

SUMMARY STATISTICS:
  max(x)                     maximum
  min(x)                     minimum
  mean(x)                    average
  sum(x)                     total
  median(x)                  median
  quantile(x)                quantiles
  var(x)                     variance
  sd(x)                      standard deviation
  cor(x, y)                  correlation between two vectors


=== DATA FRAMES AND THEIR MANIPULATION ===

CREATING A DATA FRAME:
  df <- data.frame(
    x = 1:3,
    y = c(\"h\", \"i\", \"j\"),
    z = 12:14
  )

SELECTING CONTENT:
  df[3, ]                    third row
  df[, 2]                    second column
  df[2, 3]                   row 2 column 3

TIDYVERSE OPERATIONS:

  bind_cols(df1, df2)        combine columns
  bind_rows(df1, df2)        combine rows
  filter(df, x == 2)         keep matching rows
  distinct(df, z)            unique values of z
  slice(df, 10:15)           choose rows by position
  slice_max(df, z, prop = 0.25)  top quarter by z
  pull(df, y)                extract column as vector
  select(df, x, y)           choose columns
  relocate(df, x, .after = last_col())   move a column
  rename(df, age = z)        rename variable
  arrange(df, desc(x))       reorder rows

SUMMARIES:
  summarise(df, total = sum(x))

GROUPED SUMMARIES:
  df %>%
    group_by(z) %>%
    summarise(total = sum(x))


=======================
      CHEATSHEET
=======================

FACTORISE:
  df$var <- factor(df$var)

ORDERED FACTOR (LIKERT):
  df$likert <- ordered(df$likert)

LOG TRANSFORMATION:
  df$income_log <- log(df$income + 0.001)  # avoid log(0)

QUADRATIC TERMS:
  lm(y ~ x + I(x^2), data = df)

INTERACTIONS:
  lm(y ~ x*z, data = df)

RESIDUAL DIAGNOSTICS:
  plot(model)
  car::vif(model)          # check collinearity
  lmtest::bptest(model)    # check heteroskedasticity

GENERAL INTERPRETATION TEMPLATES:
  - 'On average, holding other variables constant...'
  - 'Controlling for X, a one-unit increase in Y is associated with...'

      ")
}
