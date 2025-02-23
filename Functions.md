# Functions in PHP

## Overview

Functions in PHP allow you to group code into reusable blocks, making your programs cleaner, more efficient, and easier to maintain. Functions can accept parameters, perform operations, and return values.

In this section, we will cover the following topics:
- **Creating Functions**
- **Function Parameters**
- **Return Values**
- **Variable Scope**
- **Anonymous Functions**
- **Recursion**

## Creating Functions

A function is defined using the `function` keyword, followed by the function name and a set of parentheses that can contain parameters.

### Syntax:

```php
function functionName() {
    // Code to be executed
}
```

### Example:

```php
<?php
function greet() {
    echo "Hello, welcome to PHP functions!";
}

greet(); // Calling the function
?>
```

### Explanation:
- `greet` is a simple function that outputs a greeting message.
- Functions are called by their name followed by parentheses.

## Function Parameters

Functions can accept input parameters, which are passed inside the parentheses when calling the function. These parameters allow you to pass data into the function for processing.

### Syntax:

```php
function functionName($param1, $param2) {
    // Code to use parameters
}
```

### Example:

```php
<?php
function greet($name) {
    echo "Hello, $name!";
}

greet("Lucy"); // Passing an argument to the function
?>
```

### Explanation:
- The function `greet` accepts a parameter `$name`.
- When calling `greet`, we pass `"Lucy"` as the argument.

## Default Parameters

You can assign default values to function parameters, which will be used if no argument is provided.

### Syntax:

```php
function functionName($param1 = "Default value") {
    // Code using the parameter
}
```

### Example:

```php
<?php
function greet($name = "Guest") {
    echo "Hello, $name!";
}

greet(); // Outputs "Hello, Guest!"
greet("Lucy"); // Outputs "Hello, Lucy!"
?>
```

### Explanation:
- If no argument is passed to the `greet` function, the default value `"Guest"` will be used.

## Return Values

Functions can return values using the `return` keyword. This allows you to send data back to the caller for further processing.

### Syntax:

```php
function functionName() {
    return $value;
}
```

### Example:

```php
<?php
function add($a, $b) {
    return $a + $b;
}

$result = add(5, 3); // Calling the function and storing the result
echo $result; // Outputs 8
?>
```

### Explanation:
- The function `add` accepts two parameters, adds them together, and returns the result.
- The result of the function call is stored in the `$result` variable.

## Variable Scope

Variable scope defines where a variable can be accessed within the program. There are two main types of scope in PHP:
1. **Local Scope**: A variable defined inside a function is accessible only within that function.
2. **Global Scope**: A variable defined outside a function is accessible throughout the script.

### Example:

```php
<?php
$globalVar = "I am a global variable"; // Global variable

function test() {
    $localVar = "I am a local variable"; // Local variable
    echo $localVar; // Accessing the local variable inside the function
}

test(); // Outputs: I am a local variable
echo $globalVar; // Outputs: I am a global variable
?>
```

### Explanation:
- `$globalVar` is accessible anywhere in the script.
- `$localVar` is accessible only within the `test` function.

### Accessing Global Variables Inside Functions

To access a global variable inside a function, you must use the `global` keyword.

```php
<?php
$globalVar = "Global value";

function test() {
    global $globalVar;
    echo $globalVar; // Outputs: Global value
}

test();
?>
```

## Anonymous Functions (Closures)

Anonymous functions, also known as closures, are functions that are defined without a name. These functions are often used as callback functions or passed as arguments to other functions.

### Syntax:

```php
$functionName = function() {
    // Code to be executed
};
```

### Example:

```php
<?php
$greet = function($name) {
    echo "Hello, $name!";
};

$greet("Lucy"); // Outputs: Hello, Lucy!
?>
```

### Explanation:
- The function is stored in the `$greet` variable and can be called like a regular function.

## Recursion

Recursion occurs when a function calls itself in order to solve a problem. This technique is useful for problems that can be broken down into smaller subproblems of the same type.

### Syntax:

```php
function recursiveFunction() {
    if (condition) {
        recursiveFunction(); // Call the function again
    }
}
```

### Example:

```php
<?php
function factorial($n) {
    if ($n == 0) {
        return 1; // Base case
    }
    return $n * factorial($n - 1); // Recursive call
}

echo factorial(5); // Outputs 120
?>
```

### Explanation:
- The function `factorial` calculates the factorial of a number by recursively calling itself.
- The base case (`$n == 0`) stops the recursion.

## Conclusion

In this section, we covered the essential aspects of functions in PHP:
- **Creating Functions**: Defining and calling functions.
- **Function Parameters**: Passing values to functions for processing.
- **Default Parameters**: Assigning default values to parameters.
- **Return Values**: Sending data back from functions.
- **Variable Scope**: Understanding local and global variables.
- **Anonymous Functions**: Using functions without names.
- **Recursion**: Implementing functions that call themselves.

Functions are a powerful feature in PHP that allow you to structure your code into modular, reusable blocks. By mastering functions, you'll be able to write more efficient, clean, and maintainable code.
