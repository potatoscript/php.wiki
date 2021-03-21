# File
* [Basic definition](#Basic-definition)
* [JSON File Write and Read](#JSON-Write-Read)
* Output to Excel : `header("content-type:application/vnd.ms-excel");`
* [Read File](#Read-File) 
* [Upload File](#Upload-File) 


# Basic-definition
- Directory of current included file
- if a script called 'database.php' which is included from anywhere on the filesystem would like to include the script 'database_class.php', which lays in the same directory
```php
   include_one(dirname(__FILE__).`/database_class.php`);
```
- __FILE__     : The full path and filename of the file with symlinks resolved. If used inside an include. 
                 The name of the included file is returned. 
- __LINE__     : The current line number of the file. 
- __DIR__      : The directory of the file. If used inside an include, the directory of the included file is returned. 
                 This is equivalent to dirname(__FILE__)
- __FUNCTION__ : The function name
- __CLASS__    : The class name, included the namespace it was declared in (Foo\Bar) 
##### [home](#File) 
# JSON-Write-Read
```php
   header('Content-Type:application/json');
   $content = "../../apps/".$_POST["file"];
   $datalist = json_decode(file_get_contents($content),true);
   echo json_encode($datalist); 
   $fp = fopen('../../data.json','w');
   fwrite($fp,json_encode($datalist));
   fwrite($fp);
   _.$Params('file','data.json'); //my own function
```
##### [home](#File) 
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
```php
   echo 'addExpandCollapseAll();startParentNode('2010');';
   $directory = "tcd/2010/";
   if($handle = opendir($directory)){
     while($file = readdir($handle)){
        if($file!='.' && $file != '..'){
           echo 'addNode(\'<a href="'.$directory.$file.' ">'.$file.'</a>\');';
        }
     }
   }
   echo 'endParentNode();';
```
##### [home](#File) 
# Upload-File 
```php
   $name = $_FILES['file']['name'];
   $size = $_FILES['file']['size'];
   $type = $_FILES['file']['type'];
   $tmp_name = $_FILES['file']['tmp_name'];
   if(isset($name)){
      if(!empty($name)){
         $location = 'uploads/';
         if(move_uploaded_file($tmp_name,$location,$name)){
            echo 'uploaded!';
         }
      }else{
         echo 'please choose a file.';
      }
   }
   <form action="upload.php" method="POST" enctype="multipart/form_data">
      <input type="file" name="file">
      <input type="submit" value="submit">
   </form>
```
##### [home](#File) 


