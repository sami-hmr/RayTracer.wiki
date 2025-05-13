## libconfig++ documentation resume

### variables

create a variable in the .cfg files:
```cfg
variable = value
```
write the name of the variable, an equal character and the value

#### all the different values possible:

- **boolean**: ```bool = true```
- **int**: ```int  = -234```
- **unsigned int**: ```uint = 1234```
- **float**: ```float = 0.42```
- **string**: ```string = "this is a string```

***note: all the numeric values are converted into the correct format, you can put a int into a float and it will be converted***

### objects

create a object variable:
```
obj = {
   int = 2
   str = "this is a string inside an object"
};
```

an object is a value that contains variables.

***note: ';' is optional***

### lists

create a list variable:
```
list = (1, 1, 1);
```
a list is a suite of values placed between parentheses '()' and separated with commas ','.

***note: a list can also contain objects***: ```objects = ({ name = "name" }, { value = "hey" });```

for a more complete documentation with developer side, go check the [the real doc](https://hyperrealm.github.io/libconfig/libconfig_manual.html)