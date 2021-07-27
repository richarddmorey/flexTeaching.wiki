

## Warnings

* **Never use set.seed() inside a flexTeaching assignment!** flexTeaching manages the random seeds; that's its whole purpose, so setting a random seet inside an an assignment will render it useless. If you'd to run some code with a fixed random seed, use the function [`R.utils::withSeed()`](https://rdrr.io/cran/R.utils/man/withSeed.html), e.g.

```
# Use seed "123"
R.utils::withSeed(
{
    y = rnorm(1)
}, 123)

y
# [1] -0.5604756 
# (in R 4.1)
``` 

