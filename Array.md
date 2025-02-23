# Arrays in PHP

## Overview

An **array** in PHP is a data structure that can hold multiple values under a single variable. Arrays allow you to store and manage collections of data in an organized manner. PHP supports both indexed and associative arrays, and understanding them is essential for efficient coding.

In this section, we will cover the following topics:
- **What are Arrays?**
- **Indexed Arrays**
- **Associative Arrays**
- **Multidimensional Arrays**
- **Array Functions**
- **Sorting Arrays**
- **Array Manipulation**

## What are Arrays?

An array in PHP allows you to store more than one value in a single variable. The array can contain different types of values like integers, strings, objects, and even other arrays.

### Example:

```php
<?php
$colors = ["Red", "Green", "Blue"];
print_r($colors); // Prints the entire array
?>
```

### Explanation:
- The variable `$colors` holds an array of three string values: "Red", "Green", and "Blue".
- The function `print_r()` is used to print the contents of the array in a readable format.

## Indexed Arrays

Indexed arrays are arrays where the index (key) is automatically assigned by PHP and starts from `0`. These arrays can store a list of values.

### Syntax:

```php
$array = array(value1, value2, value3);
```

Or using the short array syntax:

```php
$array = [value1, value2, value3];
```

### Example:

```php
<?php
$fruits = ["Apple", "Banana", "Cherry"];
echo $fruits[0]; // Outputs: Apple
?>
```

### Explanation:
- `$fruits` is an indexed array, and you can access individual elements using the array index.
- `$fruits[0]` accesses the first element, "Apple".

## Associative Arrays

Associative arrays allow you to assign custom keys (strings) to the values. This provides more meaningful access to the data, as you can reference elements by a descriptive name rather than an index.

### Syntax:

```php
$array = array("key1" => value1, "key2" => value2);
```

Or using the short array syntax:

```php
$array = ["key1" => value1, "key2" => value2];
```

### Example:

```php
<?php
$person = [
    "name" => "Lucy",
    "age" => 30,
    "city" => "Fukuoka"
];

echo $person["name"]; // Outputs: Lucy
?>
```

### Explanation:
- `$person` is an associative array, and elements are accessed using keys like `"name"`, `"age"`, and `"city"`.
- `$person["name"]` accesses the value `"Lucy"`.

## Multidimensional Arrays

A multidimensional array is an array containing one or more arrays. You can create arrays with multiple levels, similar to a table or grid structure.

### Syntax:

```php
$array = array(
    array(value1, value2),
    array(value1, value2)
);
```

### Example:

```php
<?php
$students = [
    ["name" => "Alice", "age" => 22],
    ["name" => "Bob", "age" => 24],
    ["name" => "Charlie", "age" => 23]
];

echo $students[0]["name"]; // Outputs: Alice
?>
```

### Explanation:
- `$students` is a multidimensional array, where each element is an associative array containing student information.
- `$students[0]["name"]` accesses the name of the first student, "Alice".

## Array Functions

PHP provides a variety of built-in functions for working with arrays. These functions help with adding, removing, and modifying array elements, as well as performing other common operations.

### Example:

```php
<?php
$array = [1, 2, 3, 4, 5];

// Adding elements to the end of an array
array_push($array, 6); // Adds 6 to the end of the array
print_r($array);

// Removing the last element from an array
array_pop($array); // Removes 6 from the array
print_r($array);

// Merging two arrays
$array2 = [7, 8];
$mergedArray = array_merge($array, $array2); // Merges both arrays
print_r($mergedArray);
?>
```

### Explanation:
- `array_push()` adds an element to the end of an array.
- `array_pop()` removes the last element from the array.
- `array_merge()` merges two or more arrays together.

### Commonly Used Array Functions:
- `count($array)` – Returns the number of elements in an array.
- `in_array($value, $array)` – Checks if a value exists in an array.
- `array_keys($array)` – Returns all the keys of an array.
- `array_values($array)` – Returns all the values of an array.
- `array_flip($array)` – Flips the keys and values of an array.

## Sorting Arrays

PHP provides several functions to sort arrays in different ways. You can sort arrays by values, keys, or even reverse order.

### Sorting by Values:

```php
<?php
$fruits = ["Banana", "Apple", "Cherry"];
sort($fruits); // Sorts the array in ascending order
print_r($fruits); // Outputs: Array ( [0] => Apple [1] => Banana [2] => Cherry )
?>
```

### Sorting by Keys:

```php
<?php
$person = [
    "name" => "Lucy",
    "age" => 30,
    "city" => "Fukuoka"
];

ksort($person); // Sorts the array by keys in ascending order
print_r($person);
?>
```

### Reverse Sorting:

```php
<?php
$fruits = ["Banana", "Apple", "Cherry"];
rsort($fruits); // Sorts the array in descending order
print_r($fruits); // Outputs: Array ( [0] => Cherry [1] => Banana [2] => Apple )
?>
```

### Explanation:
- `sort()` sorts the array by values in ascending order.
- `ksort()` sorts the array by keys.
- `rsort()` sorts the array in descending order.

## Array Manipulation

You can manipulate arrays using various functions to add, remove, or modify elements.

### Example of Removing Elements:

```php
<?php
$fruits = ["Apple", "Banana", "Cherry"];

// Removing an element by key
unset($fruits[1]); // Removes "Banana" from the array
print_r($fruits); // Outputs: Array ( [0] => Apple [2] => Cherry )
?>
```

### Explanation:
- `unset()` removes an element from the array by key.

### Example of Shifting and Unshifting:

```php
<?php
$fruits = ["Apple", "Banana", "Cherry"];

// Shifting (removes the first element)
$firstFruit = array_shift($fruits);
echo $firstFruit; // Outputs: Apple
print_r($fruits); // Outputs: Array ( [0] => Banana [1] => Cherry )

// Unshifting (adds an element to the beginning)
array_unshift($fruits, "Grape");
print_r($fruits); // Outputs: Array ( [0] => Grape [1] => Banana [2] => Cherry )
?>
```

### Explanation:
- `array_shift()` removes the first element from the array.
- `array_unshift()` adds an element to the beginning of the array.

## Conclusion

In this section, we covered the following topics:
- **Indexed Arrays**: Arrays with automatically assigned numeric indices.
- **Associative Arrays**: Arrays with custom keys.
- **Multidimensional Arrays**: Arrays containing other arrays.
- **Array Functions**: Built-in functions for array manipulation.
- **Sorting Arrays**: Sorting arrays by values, keys, or in reverse order.
- **Array Manipulation**: Adding, removing, and modifying array elements.

Arrays are an essential part of PHP, enabling you to manage and organize data efficiently. With PHP's powerful array functions, you can easily work with complex data structures and perform operations that are critical for building dynamic applications.



* Associative Arrays
```php
   $actions = array('fingers'=>'hand', 'toes'=>'foot');
   echo $actions['fingers']; // output => hand
```
* Bring in array data to PHP : `$array_d = explode(',',$_POST['js_array_data']);`
* Clear an array : `unset($array);`
* [Multi-dimensional Arrays](#Multi-dimensional-Arrays)
* [Sorting Arrays](#Sorting-Arrays)

# Multi-dimensional-Arrays
```php
   $food = array('Healthy'=>array('salad','Pasta'), 'Unhealthy' => array('Pizza','Icecream'));
   echo $food['Healthy'][0];
   foreach($food as $element => $inner_array){
      echo $element.'<br>';
      foreach($inner_array as $item){
         echo $item.'<br>';
      }
   }
```

# Sorting-Arrays
- in_array()
```php
   if(!in_array($arry1,$arry2)){ //$arry2 must be declared first -> $array2[0] = xxx;
      $array2[$n] = $arry1;
      $n++;
   }
```
- sorting multiple arrays
```php
   $arry1 = array(10,100,100,0);
   $arry2 = array(1,3,2,4);
   array_multisort($arry1,SORT_DESC,$arry2); // $arry1 -> order, $arry2 -> value to sort
```




