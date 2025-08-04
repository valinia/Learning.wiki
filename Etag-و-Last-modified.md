## Etag:

<div dir="rtl">

**etag یک شناسه یکتا در header برای داده های حساس مثل فایل های static(jpg, html, css, ...)‌ ‌‌‌‌و json های api و template های سمت سرور است که با هر بار تغییر عوض می شود.**

### انواع Etag:

**✅ ETag معمولی (Strong):**
</div>

```http
ETag: "abc123"
```
<div dir="rtl">

### ⚠️ ETag ضعیف (Weak):

<div/>
<div dir="auto">

```http
ETag: W/"abc123"
```
<div/>

<div dir="rtl">

### فرق Etag عادی و ضعیف:
 در Etag  معمولی کوچکترین تغییر موجب ساخت شناسه جدید می شود اما در حالت ضعیف یا weak تغییرات جزئی موجب تغییر شناسه نمی شود مثال:
اگر در ار سال json دو حالت زیر وچود داشته باشد:

<div/>
<div dir="ltr">

```python
json = {'name': 'Ali', 'age': 18}
...
#یا
json = {'age': 18, 'name': 'Ali'}
```

<div/>

<div dir="rtl">

در حالت weak برای ارسال json با این تغییر Etag جدید درست نمی شود اما در حالت عادی تغییر می یابد

<div dir="ltr">

## Last modified:

<div/>
<div dir="rtl">

**Last modified نشان دهنده تاریخ تغییرات یک داده حساس است که در header وجود دارد و ساختارش شبیه زیر است:**

<div/>

<div dir="ltr">

```http
Last-Modified: Mon, 04 Aug 2025 10:15:30 GMT
```
<div/>

<div dir="rtl">

### 🧭 دقیقاً کجا استفاده میشه؟
در پاسخ‌های HTTP که از سمت سرور به مرورگر یا کلاینت برمی‌گرده. مثلا وقتی مرورگر یک عکس، CSS یا API رو درخواست می‌کنه، سرور در پاسخ Last-Modified رو می‌فرسته تا بگه این فایل یا داده آخرین بار کی تغییر کرده.

### 🌀 کاربرد دقیقش چیه؟
✅ کاربرد اصلی:
برای کاهش حجم درخواست‌ها و پاسخ‌ها (Performance و Caching).

### روند کامل:

**مرورگر از سرور می‌پرسه:**

<div/>
<div dir="ltr">

```http
GET /file.css HTTP/1.1
```

<div/>
<div dir="rtl">

**سرور جواب می‌ده:**

<div/>
<div dir="ltr">

```http
HTTP/1.1 200 OK
Content-Type: text/css
Last-Modified: Mon, 04 Aug 2025 10:15:30 GMT
```
<div/>
<div dir="rtl">

**حالا دفعه‌ی بعدی که مرورگر بخواد این فایل رو بگیره، می‌فرسته:**

<div/>
<div dir="ltr">

```http
GET /file.css HTTP/1.1
If-Modified-Since: Mon, 04 Aug 2025 10:15:30 GMT
```
<div/>
<div dir="rtl">

**اگه فایل تغییر نکرده باشه، سرور می‌گه:**

<div/>
<div dir="ltr">

```http
HTTP/1.1 304 Not Modified
```
<div/>
<div dir="rtl">

یعنی فایل تغییر نکرده، پس مرورگر از کش خودش استفاده می‌کنه و دیگه فایل رو دوباره نمی‌گیره ✅
<div/>
