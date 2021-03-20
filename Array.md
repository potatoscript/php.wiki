# Array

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




