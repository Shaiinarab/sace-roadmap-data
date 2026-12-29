# مهندسی داده در ۲۰۲۶ — منابع، ابزارها و بازطراحی مسیر SACE

**شناسه:** deep-research-2026  
**تاریخ بررسی منابع:** ۲۰۲۶-۱۲-۲۵  
**مخاطب:** دانشجوی ایرانی با بودجه محدود، بدون کارت بین‌المللی و بدون تمایل به KYC

## خلاصه اجرایی

برای شروع مهندسی داده نیازی به حساب ابری پولی، GPU یا اشتراک خارجی نیست. مسیر کم‌هزینه و قابل اتکا این است:

**SQL + SQLite/DuckDB + Python + یک ابزار DataFrame + Parquet + آزمون کیفیت داده + گزارش قابل بازتولید.**

ابزارهای توزیع‌شده و orchestration مثل Spark و Airflow را بعد از ساخت یک pipeline محلی اضافه کن. ابزار پیشرفته‌ای که هنوز مسئله‌اش را نداری، مهارت نیست؛ هزینه نگه‌داری است.

**محدودیت دسترسی:** صفحات رسمی و منابع عمومی در ۲۰۲۶-۱۲-۲۵ بررسی شدند، اما اتصال از شبکه داخل ایران، ساخت حساب روی سرویس‌های تعاملی، محدودیت‌های تحریمی و دسترسی به Slack/YouTube/سرویس‌های ابری به‌صورت میدانی آزمایش نشده‌اند. بنابراین دسترسی از ایران برای همه منابع در جدول OPEN است. رایگان بودن محتوا، رایگان بودن compute یا دسترسی منطقه‌ای را ثابت نمی‌کند.

## الف) ده منبع ارزشمند و کم‌هزینه

| منبع | کاربرد | هزینه و حساب | دسترسی از ایران | بررسی |
|---|---|---|---|---|
| [Data Engineering Zoomcamp 2027](https://datatalks.club/courses/de-zoomcamp) | دوره ۱۲ هفته‌ای با pipeline واقعی، ingestion، orchestration، warehouse، dbt، batch و streaming | محتوای خودآموز رایگان و عمومی؛ گواهی فقط در cohort زنده و پس از capstone/peer review؛ Slack و ثبت‌نام حساب می‌خواهند | OPEN؛ cloud labها را پیش‌نیاز فرض نکن | 2026-12-25 |
| [SQLBolt](https://sqlbolt.com/) | تمرین تعاملی SQL از SELECT تا JOIN، NULL، aggregate و ساخت جدول | درس‌های مرورگری رایگان؛ در صفحه درس حساب یا پرداختی برای شروع لازم نیست | OPEN | 2026-12-25 |
| [SQLite Documentation](https://sqlite.org/docs.html) | پایگاه‌داده محلی، SQL، تراکنش، index، JSON و window function | مستندات عمومی و رایگان؛ بدون حساب؛ SQLite در public domain است | OPEN | 2026-12-25 |
| [PostgreSQL 19 Tutorial](https://www.postgresql.org/docs/current/tutorial.html) | مفاهیم رابطه‌ای، join، aggregate، view، foreign key، transaction و window function | مستندات رسمی و رایگان؛ بدون حساب؛ نرم‌افزار متن‌باز | OPEN | 2026-12-25 |
| [DuckDB Quickstart](https://duckdb.org/docs/current/quickstart) | تحلیل محلی CSV و Parquet با SQL، بدون راه‌اندازی سرور | مستندات و اجرای محلی رایگان؛ برای تمرین CLI حساب ابری لازم نیست | OPEN؛ نسخه مرورگری را جایگزین مسیر محلی نکن | 2026-12-25 |
| [Polars User Guide](https://docs.pola.rs/user-guide/) و [مخزن رسمی](https://github.com/pola-rs/polars) | DataFrame، lazy query، streaming، schema و پردازش داده بزرگ‌تر از RAM | مستندات و کتابخانه متن‌باز؛ اجرای محلی رایگان؛ بدون حساب | OPEN؛ صفحه مستندات در ابزار مرور مستقیم خطا داد، اما مخزن رسمی و صفحه مستندات در نتایج رسمی موجود بود | 2026-12-25 |
| [pandas User Guide](https://pandas.pydata.org/docs/user_guide/) | پاک‌سازی، missing values، join، groupby، time series و خواندن/نوشتن فایل | مستندات و کتابخانه متن‌باز؛ نصب محلی رایگان؛ بدون حساب | OPEN | 2026-12-25 |
| [Apache Arrow Documentation](https://arrow.apache.org/docs/) | قالب ستونی حافظه، تبادل داده، IPC، Parquet و اتصال ابزارها | مستندات رایگان؛ پروژه متن‌باز؛ بدون حساب | OPEN | 2026-12-25 |
| [dbt Developer Hub](https://docs.getdbt.com/docs/introduction) و [انتشارهای dbt](https://github.com/dbt-labs/dbt/releases) | SQL transformation، مدل‌سازی، تست، مستندسازی و lineage | dbt Core برای اجرای محلی رایگان و متن‌باز است؛ سرویس‌های میزبانی‌شده و بعضی قابلیت‌های پلتفرم اختیاری‌اند و ممکن است پولی باشند | OPEN؛ مسیر محلی را انتخاب کن | 2026-12-25 |
| [World Bank Open Data](https://data.worldbank.org/) و [قواعد مجوز](https://datacatalog.worldbank.org/public-licenses) | داده‌های توسعه، اقتصاد، سلامت، آموزش و شاخص‌های کشورها | دسترسی عمومی رایگان؛ مجوز پیش‌فرض داده‌های تولیدشده توسط بانک جهانی CC BY 4.0 است، اما بعضی مجموعه‌ها مجوز متفاوت دارند | OPEN | 2026-12-25 |

### منبع داده مکمل: Our World in Data

[OWID Data Catalog](https://ourworldindata.org/data) و [Grapher CSV API](https://docs.owid.io/projects/etl/api/chart-api/) برای دانلود CSV و metadata مفیدند. اما **تمام داده‌های OWID را CC BY 4.0 فرض نکن**: داده‌های تولیدشده توسط OWID تحت مجوز اعلام‌شده خودشان‌اند؛ بسیاری از نمودارها داده شخص ثالث دارند و مجوز منبع اصلی را به ارث می‌برند. برای هر شاخص، بخش «Learn more about this data» و منبع/مجوز همان نمودار را بررسی کن.

### ترتیب پیشنهادی

1. SQLBolt برای شروع سریع و SQLite برای تمرین محلی.
2. PostgreSQL برای فهم database واقعی، transaction و query planning.
3. DuckDB برای تحلیل فایل‌های CSV/Parquet بدون سرور.
4. Python و pandas یا Polars برای پاک‌سازی و transformation؛ هر دو را از روز اول لازم نیست یاد بگیری.
5. Arrow/Parquet برای تبادل و ذخیره ستونی.
6. dbt Core برای مدل‌سازی SQL و تست؛ Airflow فقط وقتی چند pipeline و وابستگی زمانی واقعی داری.
7. Zoomcamp برای یک مسیر end-to-end ساختارمند؛ cloud labs را با نسخه محلی جایگزین کن اگر حساب/اعتبار ابری در دسترس نیست.

## ب) تغییرات مهم از ۲۰۲۴ تا پایان ۲۰۲۶

### ۱. تحلیل محلی قدرتمندتر شده است

- **DuckDB 1.5.0** در ۹ مارس ۲۰۲۶ منتشر شد؛ از نکات انتشار آن CLI جدید، نوع VARIANT و نوع GEOMETRY است. خط LTS نسخه 1.4 در سپتامبر ۲۰۲۶ به پایان پشتیبانی رسید. برای دانشجوی کم‌هزینه، DuckDB یک گزینه local-first مهم است: فایل CSV/Parquet را مستقیماً query می‌کند و برای تمرین به warehouse ابری نیاز ندارد.
- **Polars** یک موتور DataFrame نوشته‌شده با Rust است؛ lazy execution، query optimization، streaming و پردازش out-of-core دارد. این ویژگی‌ها آن را برای pipelineهای بزرگ‌تر از RAM جذاب می‌کنند، اما جایگزین فهم SQL، schema و کیفیت داده نیستند.
- **Apache Arrow 27.0.0** در مستندات جاری دیده می‌شود. Arrow یک قالب ستونی مستقل از زبان برای حافظه و تبادل داده است؛ IPC، Parquet و ابزارهای چندزبانه را به هم نزدیک می‌کند. در مسیر آموزشی باید تفاوت Arrow (حافظه/تبادل) و Parquet (فایل ستونی) روشن شود.

### ۲. پایگاه‌داده و SQL همچنان هسته‌اند

- **PostgreSQL 19** در ۱۹ نوامبر ۲۰۲۶ منتشر شده و مستندات جاری به نسخه ۱۹ اشاره می‌کنند. آموزش نباید فقط روی syntax سطحی SELECT متوقف شود؛ transaction، constraint، index، window function و query plan هم لازم‌اند.
- **SQLite** همچنان انتخاب مناسب برای شروع محلی و بدون سرور است؛ برای تمرین schema، join، transaction و window function کافی است. پس از آن PostgreSQL تفاوت‌های یک DBMS سرویس‌محور را نشان می‌دهد.

### ۳. Data engineering فراتر از ETL ساده رفته است

- **Apache Airflow 3.2.0** در ۷ آوریل ۲۰۲۶ منتشر شد؛ از جمله قابلیت‌های آن asset partitioning برای orchestration آگاه از داده است. Airflow ابزار مرحله اول نیست؛ برای workflowهای چندمرحله‌ای و زمان‌بندی‌شده است.
- **Apache Iceberg 1.12.0** در ۲۹ سپتامبر ۲۰۲۶ منتشر شد؛ تغییرهای آن شامل پشتیبانی بهتر از Variant و داده‌های geospatial است. Iceberg، Delta و Hudi نمونه‌های open table format هستند؛ این مباحث برای سطح پیشرفته‌اند، نه پیش‌نیاز سواد داده.
- **dbt Core 1.12.8** در ۲ دسامبر ۲۰۲۶ منتشر شده است. مستندات dbt چند مسیر نسخه و قابلیت پلتفرمی را نشان می‌دهند؛ نسخه مستندات پلتفرم را با نسخه بسته dbt Core یکی نگیرید.
- **Data Engineering Zoomcamp 2027** مسیرهای Python، SQL، ingestion، orchestration، warehouse، dbt، batch، streaming و AI data platforms را کنار هم قرار داده است. خودآموزی رایگان است؛ cohort زنده، peer review و گواهی سازوکار جداگانه دارند.

### ۴. استاندارد حرفه‌ای پروژه بالاتر رفته است

در یک پروژه واقعی، فقط «کد اجرا شد» کافی نیست. انتظار معقول این است که schema، منبع و مجوز داده، تست کیفیت، زمان تازگی، lineage، لاگ، رفتار در برابر داده خالی، خطای قابل تشخیص و روش بازتولید ثبت شوند. این‌ها به‌ویژه در pipelineهای داده مهم‌اند، چون خروجی غلط می‌تواند ظاهراً معتبر به نظر برسد.

### ۵. AI در کار داده

LLM می‌تواند SQL اولیه، توضیح query plan یا نمونه تست بسازد؛ اما نباید منبع حقیقت باشد. query تولیدشده را با schema واقعی، تست‌های ثابت، شمارش ردیف، کنترل null/duplicate و مقایسه نتیجه با یک محاسبه مستقل بسنج. هر داده ساختگی باید صریحاً برچسب synthetic داشته باشد.

## پ) لینک‌ها و وضعیت فعلی سایت

### نتیجه بررسی

- صفحه زنده https://shaiinarab.github.io/sace-roadmap-data/ در ابزار مرور این بررسی قابل دریافت نبود؛ بنابراین HTTP status و redirect نهایی آن **OPEN** است.
- آخرین اجرای GitHub Pages روی commit مورخ ۲۴ دسامبر ۲۰۲۶ با نتیجه success ثبت شده است. این، موفقیت build/deploy workflow را نشان می‌دهد؛ تضمین دسترسی از همه شبکه‌ها نیست.
- منابع فعلی track.json شامل SQLite، PostgreSQL، Our World in Data، pandas و Data Viz Project هستند. صفحات رسمی SQLite، PostgreSQL، pandas و Data Viz Project باز شدند؛ برای OWID باید مجوز هر شاخص جداگانه بررسی شود.
- چهار لینک ادامه مسیر به مخزن‌های AI، Quant، FinTech و Software Engineering اشاره دارند؛ هر چهار مخزن GitHub وجود دارند، اما صفحه GitHub Pages آن‌ها در ابزار مرور قابل دریافت نبود. وضعیت HTTP زنده آن‌ها OPEN است.

### اشکال‌های محتوایی قابل اثبات در فایل‌های مخزن

1. **track.json → sources:** توضیح منبع Our World in Data آن را به‌طور کلی CC BY 4.0 معرفی می‌کند. این تعمیم درست نیست؛ OWID می‌گوید مجوز داده‌های ثالث به منبع اصلی بستگی دارد.
2. **track.json → stages[2].goal:** عبارت «چهار ابزاری که ۹۰٪ کار را می‌کنند» عددی بدون منبع است. حذف شود.
3. **track.json → stages[1]:** معیار «بدون ردیف تکراری» بیش از حد ساده است؛ تکرار ممکن است در grain داده معتبر باشد. باید کلید یکتا و قاعده deduplication مستند شود.
4. **track.json → stages[4]:** قاعده «محور Y از صفر شروع شود یا شکست بخورد» برای همه نمودارها دقیق نیست. در نمودار میله‌ای معمولاً مبدا صفر مهم است؛ در سری زمانی باید بازه، واحد و دلیل مقیاس انتخابی روشن باشد.
5. **track.json → stages[5]:** pipeline فقط «یک دستور» نیست؛ باید deterministic و idempotent باشد و schema، row count، لاگ و شکست را کنترل کند.
6. **track.json → stages[7]:** داشبورد باید freshness threshold، زمان آخرین داده، وضعیت stale/empty و خطای منبع را نمایش دهد؛ فقط نشان دادن یک timestamp کافی نیست.
7. **index.html و stages.html → diagnostic:** موتور تشخیصی فعلی برای هر مرحله یک سوال دارد، اما متن نتیجه از «مسلط بودن» صحبت می‌کند. یک سوال چندگزینه‌ای برای اثبات تسلط کافی نیست؛ باید ابزار را «پیشنهاد نقطه شروع» معرفی کند.
8. **AGENTS.md و README.md → Regenerate:** دستور بازتولید به فایل ../../.openclaw/tmp/build-track.py اشاره می‌کند؛ این فایل در مخزن موجود نیست و پوشه scripts هم وجود ندارد. بازتولید از clone تازه قابل تکرار نیست. این یک نقص نگه‌داری مستندات/ساخت است، نه لینک بیرونی مرده.

### محدودیت بررسی

این گزارش، بررسی کامل HTTP همه لینک‌های سایت نیست. آیتم مستقل link-audit باز می‌ماند تا همه URLهای outbound با ابزار HTTP و وضعیت نهایی بررسی شوند. هیچ لینک مرده‌ای را صرفاً از روی خطای ابزار مرور، مرده اعلام نمی‌کنم.

## ت) حداقل پورتفولیوی قابل دفاع

سه پروژه خوب و بازتولیدپذیر بهتر از ده notebook بدون توضیح‌اند.

| پروژه | حداقل خروجی | معیار کیفیت |
|---|---|---|
| ۱. Data audit | یک dataset عمومی با schema، grain، مجوز، null/duplicate/outlier و گزارش کیفیت | تصمیم‌های پاک‌سازی مستند؛ داده خام حفظ شده؛ هیچ ردیف بی‌دلیل حذف نشده |
| ۲. End-to-end batch pipeline | دریافت CSV/API، ذخیره Parquet، بارگذاری/query در DuckDB، transformation با SQL/Python | اجرای یک‌دستوری، idempotent، log، row count، تست schema و اجرای دوباره بدون داده تکراری |
| ۳. Analytics product | سه پرس‌وجوی تحلیلی، نمودار، داشبورد و گزارش یک‌صفحه‌ای | منبع، واحد، بازه زمانی، freshness، محدودیت و تصمیم پیشنهادی روشن |
| ۴. Analytics engineering (اختیاری) | dbt Core project با model، test، docs و lineage | تست not-null/unique/relationships و خروجی قابل بازتولید |
| ۵. Streaming (اختیاری پیشرفته) | pipeline محلی با داده رویدادی و consumer | تعریف ordering، duplicate delivery، retry و recovery؛ نه صرفاً اجرای Kafka |

هر مخزن باید README اجرا، مجوز داده، نسخه ابزارها، فایل dependency، تست، CI، نمونه خروجی، تصمیم معماری و محدودیت‌ها داشته باشد. داده شخصی یا scrape بدون مجوز برای پر کردن portfolio استفاده نشود.

## ث) پنج روش استفاده از AI بدون واگذاری یادگیری

1. **Socratic SQL tutor:** مدل فقط یک سوال در هر نوبت بپرسد؛ تا وقتی خودت query و انتظار خروجی را ننوشته‌ای، جواب ندهد.
2. **Query-plan challenger:** query خودت و schema را بده؛ از مدل بخواه چند فرض درباره performance و index مطرح کند. سپس EXPLAIN/EXPLAIN ANALYZE را خودت اجرا کن.
3. **Data-quality adversary:** از مدل بخواه dataset آزمایشی با null، duplicate، key violation، timezone mismatch و schema drift بسازد. آن را با داده واقعی اشتباه نگیر.
4. **Visualization reviewer:** نمودار را بده و بخواه واحد، مقیاس، برش محور، نمونه، بازه و ادعای علی را نقد کند؛ تصمیم نهایی را با منبع و محاسبه بگیر.
5. **AI-free viva:** پس از هر مرحله، مدل ده دقیقه سوال شفاهی درباره grain، join cardinality، null semantics، idempotency و freshness بپرسد. پاسخ باید بدون AI و با اشاره به artifact واقعی باشد.

اعلان استفاده از AI را نگه دار: ابزار، کار مستقل پیش از AI، پیشنهاد AI، موارد ردشده، تست/منبع راستی‌آزمایی و چیزی که بدون AI می‌توانی توضیح دهی. هیچ API key، داده شخصی یا داده محرمانه را به سرویس عمومی نده.

## پیشنهادهای مشخص برای این مخزن

1. **track.json → sources:** SQLite/PostgreSQL را حفظ کن؛ DuckDB، Polars، Apache Arrow، dbt Core، DataTalksClub، World Bank و OWID Grapher API را اضافه کن. برای هر dataset فیلد source، license، attribution، checked_at و access_status داشته باش. مجوز OWID را به‌صورت per-dataset ثبت کن.
2. **track.json → stages[0]:** به انتخاب dataset، grain، تاریخ snapshot، منبع، مجوز، واحد، privacy و سوال قابل اندازه‌گیری اضافه کن.
3. **track.json → stages[1]:** مفهوم grain، primary/foreign key، nullability و unique constraint را آموزش بده؛ «ردیف تکراری» را بدون قاعده حذف نکن.
4. **track.json → stages[2]:** ادعای ۹۰٪ را حذف کن؛ CTE، window function، NULL semantics، join cardinality و یک query plan ساده اضافه کن.
5. **track.json → stages[3]:** کیفیت داده را به dimensions مشخص تبدیل کن: completeness، uniqueness، validity، consistency و timeliness. برای هر تصمیم پاک‌سازی before/after ثبت شود.
6. **track.json → stages[4]:** تفاوت نمودار میله‌ای و خطی را توضیح بده؛ منبع، واحد، بازه، تعداد نمونه و مقیاس محور در هر نمودار اجباری باشد.
7. **track.json → stages[5]:** یک pipeline محلی با DuckDB + Python/Polars + Parquet بساز؛ idempotency، schema check، logging و اجرای دوباره بدون duplicate معیار پذیرش باشد.
8. **track.json → stages[6]:** گزارش را به سه بخش observation، interpretation و recommendation تقسیم کن؛ correlation را از causation جدا کن و uncertainty/limitations را بنویس.
9. **track.json → stages[7]:** freshness threshold، stale state، empty state، source watermark، data-quality status و آخرین اجرای موفق را به داشبورد اضافه کن.
10. **AGENTS.md و README.md:** مسیر بازتولید را به اسکریپت داخل همین مخزن منتقل کن؛ تا زمان اضافه شدن generator، ادعای «قابل بازتولید از clone تازه» نکن.
11. **index.html، stages.html و assets/sace-diag.js:** آزمون تشخیصی را self-check و پیشنهاد نقطه شروع بنام؛ از ادعای تسلط/گواهی سطح پرهیز کن. اگر یک سوال برای هر مرحله می‌ماند، نتیجه نباید proficiency label بدهد.
12. **wants/:** link-audit، بازسازی generator و stage-plan-refresh را جدا نگه دار؛ گزارش پژوهشی به‌تنهایی این سه کار را تکمیل نمی‌کند.

## منابع اولیه و تاریخ بررسی

تمام لینک‌ها در ۲۰۲۶-۱۲-۲۵ بررسی شدند. تاریخ بررسی، تضمین دسترسی از ایران نیست.

- Data Engineering Zoomcamp 2027 — https://datatalks.club/courses/de-zoomcamp
- Data Engineering Zoomcamp repository — https://github.com/DataTalksClub/data-engineering-zoomcamp
- SQLBolt — https://sqlbolt.com/
- SQLite Documentation — https://sqlite.org/docs.html
- PostgreSQL 19 Tutorial — https://www.postgresql.org/docs/current/tutorial.html
- DuckDB Quickstart — https://duckdb.org/docs/current/quickstart
- DuckDB 1.5.0 release — https://duckdb.org/2026/03/09/announcing-duckdb-150
- Polars User Guide — https://docs.pola.rs/user-guide/
- Polars repository — https://github.com/pola-rs/polars
- pandas User Guide — https://pandas.pydata.org/docs/user_guide/
- Apache Arrow documentation — https://arrow.apache.org/docs/
- dbt Developer Hub — https://docs.getdbt.com/docs/introduction
- dbt releases — https://github.com/dbt-labs/dbt/releases
- Apache Airflow 3.2.0 release — https://airflow.apache.org/blog/airflow-3.2.0/
- Apache Iceberg releases — https://iceberg.apache.org/releases/
- World Bank Open Data — https://data.worldbank.org/
- World Bank dataset licenses — https://datacatalog.worldbank.org/public-licenses
- Our World in Data data catalog — https://ourworldindata.org/data
- Our World in Data Grapher API — https://docs.owid.io/projects/etl/api/chart-api/
- Our World in Data reuse/licensing FAQ — https://ourworldindata.org/faqs

**وضعیت:** گزارش پژوهشی تکمیل است. بررسی HTTP همه لینک‌ها، اصلاح سرفصل‌ها، افزودن generator داخل مخزن و بازطراحی diagnostic هنوز کارهای جداگانه‌اند.
