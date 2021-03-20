# File

* [Read File](#Read-File) 

# Read-File
```php
   $directory = 'files';
   if($handle = opendir($directory.'/')){
      echo 'search\''.$directory.'\':<br>';
      while($file= readdir($handle)){
         if($file!='.'&& file != '..'){
            echo '<a href="'.$directory.'/'.$file.'">'.$file.'</a>';
         }
      }
   }
```
