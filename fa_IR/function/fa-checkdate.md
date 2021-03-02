## shcheckdate
(PHP 5, PHP 7, PHP 8)
<div dir="rtl">

scheckdate — اعتبارسنجی تاریخ هجری شمسی
***
### توضیحات
<div dir="ltr">

```php
	bool shcheckdate ( int $year , int $month , int $day );
	bool scheckdate ( int $year , int $month , int $day );
```
</div>

بررسی اعتبار تاریخی که توسط آرگومان‌های تابع وارد می‌شود.در صورتی که پارامترها به درستی وارد شوند،یک تاریخ معتبر خواهد بود.
***
### پارامترها
|پارامتر|توضیحات|مثال|مثال|
|:-----:|:-----:|:-----:|:-----:|
|year| بین 1 تا 3،500،000 سال|1390 | 1397|
|month| بین 1 تا 12 ماه|5 | 10|
|day|تعداد روزهایی که در یک ماه قرار می‌گیرد. (وابسته به پارامتر month)|10 | 20|
***
### برگردان
در صورتی که تاریخ وارد شده معتبر باشد مقدار TRUE در غیر این صورت مقدار FALSE خواهد بود.
***
### مثال
<div dir="ltr">

```php
	//	Laep Year
	echo jcheckdate ( 1395 ,12 ,30 );	//	true
		
	//	No Laep Year
	echo jcheckdate ( 1396 ,12 ,30 );	//	false
```
</div>

