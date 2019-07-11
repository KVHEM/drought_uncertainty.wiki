Different coders comes with different background. Readability of code is much improved, if common ground is set. Coding according to common standards eases presentation of the code outside the group / department.

The specifics were discussed. Further changes are possible. 
## **Notation**
Use the snake notation in names -- separate the words with underscores.

*Example:*  
   
`lower_case_with_underscores <- function(x)`

## **Line length**
The maximum line length should go under 80 characters always, where is it possible and reasonable. There is a guide in RStudio IDE for that.     Go to:     *Options* > *Code* > *Display* > *Show margin(80)*.

## Spacing
Always place space after comma.


Place spaces around all binary operators =, <, >, !=, etc.     

*Example:*        
`x > y`     
`(x || y) > z`     

## Assignment operators
Assignment op. have to always be surrounded with empty spaces.     

*Example:*      

`const_x <- 5.451`

## Indentation
Indent with two spaces. A tab could be a different number of columns depending on your environment, but a space is always one column.    

## Braces
### Curly braces    
Opening curly brace should never go on its own line. The closing one always should.    

*Example:*      

```
for (i in 1:20) {      
  a[i] <- b      
}
```
### Lonely else
Always surround else with braces.     

*Example:*   
   
```
if (condition) {
...
} else {
...
}
```
## Variable Names
### General points 

* A variable name should describe the entity the variable represents.
* Prioritize how easy your code is to understand over how quickly you can write the code.
* Use consistent standards throughout a project to minimize the cognitive burden of small decisions.

### Specific points

* Use descriptive variable names
* Use function parameters or named constants instead of “magic” numbers
* Don’t use machine-learning specific abbreviations
* Describe what an equation or model represents with variable names
* Put aggregations at the end of variable names
* Use item_count instead of num
* Use descriptive loop indexes instead of i, j, k.
* Adopt conventions for naming and formatting across a project

## Documentation
### Comments
Use comments wherever the code chunk is not understandable on first sight.
When creating new function, next first line should give a comprehensive.       

*Example:*        

```
# Create histogram of frequency of campaigns.
hist(df$pct.spent,
  breaks = "scott",  # method for ...
  main   = "Histogram: fraction budget spent",
  xlab   = "Fraction of budget spent",
  ylab   = "Frequency (count of campaignids)")
```
### Function documentation
Try to describe function purpose and properties in the defintion.     

*Example:*      

```
dot_product <- function(x, y, ) {
# Computes dot product of two vector inputs.
# Args:
#  x: Transposed numerical vector.
#  y: Simple numerical vector.
# Returns:
#  Dot product of both x, y.
  
  x %*% y 
}	
```

## TODO's
In general, do not use them since the [Issues](https://github.com/KVHEM/drought_uncertainty/issues) feature on GitHub is much more capable.     



