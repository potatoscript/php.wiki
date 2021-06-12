```php
date_default_timezone_set('Asia/Tokyo');
$datetime = getdate();
$day = $datetime["mday"];
$month = $datetime["mon"];
$hour = $datetime["hours"];
$miniute = $datetime["minutes"];
$second = $datetime["seconds"];
if($day<10)$day='0'.$day;
if($month<10)$month='0'.$month;
if($hour<10)$hour='0'.$hour;
if($miniute<10)$miniute='0'.$miniute;
if($second<10)$second='0'.$second;
$update_date = substr($datetime["year"],2,2).$month.$day;
$update_time = substr($datetime["year"],2,2).$month.$day."(".$hour.":".$miniute.":".$second.")";

$updatedate =substr($datetime["year"],2,2).$month.$day."(".$hour.":".$miniute.":".$second.")";
```