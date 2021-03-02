## shtime
(PHP 5, PHP 7, PHP 8)
<div dir="rtl">

stime — برگردان یونیکس فعلی
***
### توضیحات
<div dir="ltr">

```php
int shtime ( int $timestamp = time() , bool $add_diff = false );
int stime ( int $timestamp = time() , bool $add_diff = false );
```
</div>

برگردان مقدار زمان(برحسب ثانیه) گذشته از تاریخ 11 دی 1348 00:00:00 GMT.

***
### پارامترها
|پارامتر|توضیحات|مثال|مثال|
|:-----:|:-----:|:-----:|:-----:|
|timestamp|زمان برحسب ثانیه|<div dir="ltr">[time()]()</div>|1214837120|
|add_diff|در صورت TRUE بودن [اختلاف زمان با سرور]() را به زمان وارد شده اضافه میکند|FALSE|TRUE|

***
### برگردان
به صورت پیش فرض زمان به اضافه زمان اختلاف با سرور را برمیگرداند.

***
### مثال
<div dir="ltr">

```php
					 // 7 days; 24 hours; 60 mins; 60 secs
$nextWeek = stime() + (7 * 24 * 60 * 60);
echo 'Now:       '. sdate('Y-m-d') ."\n";
echo 'Next Week: '. sdate('Y-m-d' ,$nextWeek) ."\n";
// or using strtotime():
echo 'Next Week: '. sdate('Y-m-d', sstrtotime('+1 week' ,$nextWeek)) ."\n";
```
</div>

مثال بالا شبیه به نمونه زیر است:
<div dir="ltr">

>Now:       1395-12-01

>Next Week: 1395-12-08

>Next Week: 1395-12-15
</div>