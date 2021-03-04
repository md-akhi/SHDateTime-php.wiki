## shgmdate
(PHP 5, PHP 7, PHP 8)
<div dir="rtl">

sgmdate — فرمت GMT/UTC تاریخ/زمان
***
### توضیحات
<div dir="ltr">

```php
string shgmdate ( string $format [, int $timestamp = time() ] );

string sgmdate ( string $format [, int $timestamp = time() ] );
```
</div>
رشته‌ای که با توجه به قالب و زمان گرینویچ (GMT) ساخته می‌شود را برمی‌گرداند.

***
### پارامترها
|پارامتر|توضیحات|مثال|مثال|
|:-----:|:-----:|:-----:|:-----:|
|format|رشته‌ای براساس قالب‌های [()shdate](./fa-date)|ِY-m-d|H:i:s|
|timestamp|زمان برحسب ثانیه|[()time]()|1214837120|

***
### برگردان
رشته تاریخ قالب بندی شده را برمی گرداند.
***
### مثال
<div dir="ltr">

```php
// Assuming today is 10 Dey 1399, 17:16:18, and that we are in the
// Mountain Standard Time (Asia/Tehran) Time Zone

$today = shgmdate("F j, Y, g:i a");                 // Dey 10, 2001, 5:16 am
$today = shgmdate("m.d.y");                         // 03.10.01
$today = shgmdate("j, n, Y");                       // 10, 3, 2001
$today = shgmdate("Ymd");                           // 20010310
$today = shgmdate('h-i-s, j-m-y, it is w Day');     // 05-16-18, 10-03-01, 1631 1618 6 Satpm01
$today = shgmdate("D M j G:i:s T Y");               // Sat Dey 10 17:16:18 MST 2001
$today = shgmdate('H:m:s \m \i\s\ \m\o\n\t\h');     // 17:03:18 m is month
$today = shgmdate("H:i:s");                         // 17:16:18
$today = shgmdate("Y-m-d H:i:s");                   // 2001-03-10 17:16:18 (the MySQL DATETIME format)
```
</div>
