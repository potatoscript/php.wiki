# String

* Line Breaks : `echo nl2br('This is an Example \n line');`
* Remove all whitespace : `$str = preg_replace('/\s+/','',$str);`
* [Search Character](#Search-Character)
* [Split String](#Split-String)
* String Length : `strlen($string);`
* String to lowercase : `strtolower("ABC") => abc`
* String to uppercase : `strtoupper("abc") => ABC`
* strpos : `substr($name,strpos($name,'.')+1);`
* [SubString](#SubString)

# Search-Character
```php
   $String1 = "abcdefg";
   $String2 = "BCD";
   if(!strstr($String1, $String2)){
     echo "not found";
   }else{
     echo "found";
   }//output => not found -> by using strstr uppercase and lowercase was concerned
```
```php
   $String1 = "abcdefg";
   $String2 = "BCD";
   if(!stristr($String1, $String2)){
     echo "not found";
   }else{
     echo "found";
   }//output => found  -> by using stristr 
```

# Split-String
- explode("-",$string);
```php
   $string = "RR6008A-000";
   $str = explode("-",$string);
   $s = $str[0]."-".substr($str[1],0,2); => RR6008A-00
```

# SubString
```php
   $string = "abc-123-999";
   substr($string,4);   => 123-999
   substr($string,0,3); => abc
   substr($string,-3);  => 999 //take the last 3 char
   substr($string,4,3); => 123
```







