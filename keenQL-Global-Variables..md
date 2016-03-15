# Global Variables for keenQL

In a nutshell, you can define global variables, or a string of text that will be replaced by another.

Example Usage:

`// vars.keenio file`

`${PROJECT_ID}=12345`


``//In query``

``count pageview({$PROJECT_ID})``

would result in 

`count pageview(12345)`

