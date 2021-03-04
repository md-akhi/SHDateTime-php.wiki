<div dir="rtl">

## فهرست ثوابت
***

|#|هجری شمسی|مشابه میلادی|توضیحات|مثال|
|:-----:|:-----:|:-----:|:-----:|:-----:|
|1|SHDateTime::ATOM|[DateTime::ATOM][ATOM]|"Y-m-d\TH:i:sP"|2005-08-15T15:52:01+00:00|
|1|SHDATE_ATOM|[DATE_ATOM][ATOM]|"|"|
|2|SHDateTime::W3C|[DateTime::W3C][W3C]|"|"|
|2|SHDATE_W3C|[DATE_W3C][W3C]|"|"|
|3|SHDateTime::RFC3339|[DateTime::RFC3339][RFC3339]|"|"|
|3|SHDATE_RFC3339|[DATE_RFC3339][RFC3339]|"|"|
|4|SHDateTime::RFC3339_EXTENDED|[DateTime::RFC3339_EXTENDED][RFC3339_EXTENDED]|"Y-m-d\TH:i:s.vP"|2005-08-15T15:52:01.000+00:00|
|4|SHDATE_RFC3339_EXTENDED|[DATE_RFC3339_EXTENDED][RFC3339_EXTENDED]|"|"|
|5|SHDateTime::ISO8601|[DateTime::ISO8601][ISO8601]|"Y-m-d\TH:i:sO"|2005-08-15T15:52:01+0000|
|5|SHDATE_ISO8601|[DATE_ISO8601][ISO8601]|"|"|
|6|SHDateTime::RFC822|[DateTime::RFC822][RFC822]|"D, d M y H:i:s O"|Mon, 15 Aug 05 15:52:01 +0000|
|6|SHDATE_RFC822|[DATE_RFC822][RFC822]|"|"|
|7|SHDateTime::RFC1036|[DateTime::RFC1036][RFC1036]|"|"|
|7|SHDATE_RFC1036|[DATE_RFC1036][RFC1036]|"|"|
|8|SHDateTime::RFC1123|[DateTime::RFC1123][RFC1123]|"D, d M Y H:i:s O"|Mon, 15 Aug 2005 15:52:01 +0000|
|8|SHDATE_RFC1123|[DATE_RFC1123][RFC1123]|"|"|
|9|SHDateTime::RFC2822|[DateTime::RFC2822][RFC2822]|"|"|
|9|SHDATE_RFC2822|[DATE_RFC2822][RFC2822]|"|"|
|10|SHDateTime::RSS|[DateTime::RSS][RSS]|"|"|
|10|SHDATE_RSS|[DATE_RSS][RSS]|"|"|
|11|SHDateTime::RFC7231|[DateTime::RFC7231][RFC7231]|"D, d M Y H:i:s \G\M\T"|Sat, 30 Apr 2016 17:52:13 GMT|
|11|SHDATE_RFC7231|[DATE_RFC7231][RFC7231]|"|"|
|12|SHDateTime::COOKIE|[DateTime::COOKIE][COOKIE]|"l, d-M-Y H:i:s T"|Monday, 15-Aug-2005 15:52:01 UTC|
|12|SHDATE_COOKIE|[DATE_COOKIE][COOKIE]|"|"|
|13|SHDateTime::RFC850|[DateTime::RFC850][RFC850]|"|"|
|13|SHDATE_RFC850|[DATE_RFC850][RFC850]|"|"|
||||||
|**تقویم**|||||
|1|CAL_SOLAR|[CAL_GREGORIAN][CAL_GREGORIAN]|||
|2|CAL_MONTH_SOLAR_SHORT|[CAL_MONTH_GREGORIAN_SHORT][CAL_MONTH_GREGORIAN_SHORT]|||
|3|CAL_MONTH_SOLAR_LONG|[CAL_MONTH_GREGORIAN_LONG][CAL_MONTH_GREGORIAN_LONG]|||
|4|SHCAL_NUM_CALS|[CAL_NUM_CALS][CAL_NUM_CALS]|||
|5|CAL_DOW_DAYNO|[CAL_DOW_DAYNO][CAL_DOW_DAYNO]|||
|6|CAL_DOW_SHORT|[CAL_DOW_SHORT][CAL_DOW_SHORT]|||
|7|CAL_DOW_LONG|[CAL_DOW_LONG][CAL_DOW_LONG]|||
||||||
|**تنظیمات**|||||
|3|SHDATE_TZONE||منطقه زمانی|Asia/Tehran ( پیش فرض )|
|1|SHDATE_TSERVER||تصحیح اختلاف زمان سرور|0 (برحسب ثانیه - پیش فرض )|
|2|SHDATE_LWORD||زبان کلمات خروجی|en_US ( پیش فرض)|
|4|SHDATE_FIRST_DAY_OF_WEEK||اولین روز هفته|0 ( شنبه - پیش فرض )|





[ATOM]: https://www.php.net/manual/en/class.datetimeinterface.php#datetime.constants.atom
[COOKIE]: https://www.php.net/manual/en/class.datetimeinterface.php#datetime.constants.cookie
[ISO8601]: https://www.php.net/manual/en/class.datetimeinterface.php#datetime.constants.iso8601
[RFC822]: https://www.php.net/manual/en/class.datetimeinterface.php#datetime.constants.rfc822
[RFC850]: https://www.php.net/manual/en/class.datetimeinterface.php#datetime.constants.rfc850
[RFC1036]: https://www.php.net/manual/en/class.datetimeinterface.php#datetime.constants.rfc1036
[RFC1123]: https://www.php.net/manual/en/class.datetimeinterface.php#datetime.constants.rfc1123
[RFC7231]: https://www.php.net/manual/en/class.datetimeinterface.php#datetime.constants.rfc7231
[RFC2822]: https://www.php.net/manual/en/class.datetimeinterface.php#datetime.constants.rfc2822
[RFC3339]: https://www.php.net/manual/en/class.datetimeinterface.php#datetime.constants.rfc3339
[RFC3339_EXTENDED]: https://www.php.net/manual/en/class.datetimeinterface.php#datetime.constants.rfc3339_extended
[RSS]: https://www.php.net/manual/en/class.datetimeinterface.php#datetime.constants.rss
[W3C]: https://www.php.net/manual/en/class.datetimeinterface.php#datetime.constants.w3c

[CAL_GREGORIAN]: https://www.php.net/manual/en/calendar.constants.php
[CAL_MONTH_GREGORIAN_SHORT]: https://www.php.net/manual/en/calendar.constants.php
[CAL_MONTH_GREGORIAN_LONG]: https://www.php.net/manual/en/calendar.constants.php
[CAL_NUM_CALS]: https://www.php.net/manual/en/calendar.constants.php
[CAL_DOW_DAYNO]: https://www.php.net/manual/en/calendar.constants.php
[CAL_DOW_SHORT]: https://www.php.net/manual/en/calendar.constants.php
[CAL_DOW_LONG]: https://www.php.net/manual/en/calendar.constants.php