## shchecktime
(PHP 5, PHP 7, PHP 8)
<div dir="rtl">

schecktime — اعتبارسنجی زمان
***
### توضیحات
<div dir="ltr">

```php
bool shchecktime ( int $hour ,int $minute ,int $second );
bool schecktime ( int $hour ,int $minute ,int $second );
```
</div>

بررسی زمانی که توسط آرگومان های تابع وارد میشود.در صورتی که پارامتر های به درستی وارد شوند ،یک زمان معتبر خواهد بود.
***
### پارامترها
|پارامتر|توضیحات|مثال|مثال|
|:-----:|:-----:|:-----:|:-----:|
|hour|بین 0 تا 23 ساعت|5 | 14|
|minute|بین 0 تا 59 دقیقه|11 | 40|
|second|بین 0 تا 59 ثانیه|10 | 20|
***
### برگردان
در صورتی که تاریخ وارد شده معتبر باشد TRUE در غیر این صورت FALSE خواهد بود.
***
### مثال
<div dir="ltr">

```php
//	Laep Year
echo shchecktime ( 1395 ,12 ,30 );	//	true
		
//	No Laep Year
echo schecktime ( 1396 ,12 ,30 );	//	false
```
</div>

