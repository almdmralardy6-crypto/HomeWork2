1️⃣ strlen() — طول النص
echo strlen("Hello");


النتيجة: 5

2️⃣ empty() — هل النص فارغ؟
$str = "";
var_dump(empty($str));


النتيجة: true

3️⃣ isset() — هل المتغير موجود وغير NULL؟
$str = "";
var_dump(isset($str));


النتيجة: true

4️⃣ is_string() — هل القيمة نصية؟
var_dump(is_string("ABC"));


النتيجة: true

5️⃣ ctype_alpha() — هل يحتوي النص على حروف فقط؟
var_dump(ctype_alpha("Hello"));


النتيجة: true

6️⃣ ctype_digit() — هل يحتوي النص على أرقام فقط؟
var_dump(ctype_digit("12345"));


النتيجة: true

🔥 القسم الثاني: دوال البحث (Search Functions)
7️⃣ strpos() — أول ظهور لنص داخل نص
echo strpos("Hello World", "World");


النتيجة: 6

8️⃣ strrpos() — آخر ظهور لنص داخل نص
echo strrpos("abc abc abc", "abc");


النتيجة: 8

9️⃣ stripos() — نفس strpos لكن بدون حساسية لحالة الأحرف
echo stripos("Hello", "h");


النتيجة: 0

🔟 str_contains() — هل يحتوي النص على قيمة؟ (PHP 8+)
var_dump(str_contains("Hello", "ell"));


النتيجة: true

1️⃣1️⃣ str_starts_with() — هل يبدأ النص بكلمة؟ (PHP 8+)
var_dump(str_starts_with("Hello", "He"));


النتيجة: true

1️⃣2️⃣ str_ends_with() — هل ينتهي النص بكلمة؟ (PHP 8+)
var_dump(str_ends_with("Hello", "lo"));


النتيجة: true

🔥 القسم الثالث: دوال الاقتطاع والتقسيم (Extract & Split)
1️⃣3️⃣ substr() — اقتطاع جزء من النص
echo substr("Hello", 1, 3);


النتيجة: ell

1️⃣4️⃣ explode() — تقسيم النص إلى مصفوفة
print_r(explode(",", "a,b,c"));


النتيجة: ["a", "b", "c"]

1️⃣5️⃣ implode() / join() — دمج مصفوفة إلى نص
echo implode("-", ["a", "b", "c"]);


النتيجة: a-b-c

1️⃣6️⃣ strtok() — تقسيم النص خطوة بخطوة
$tok = strtok("Hello World PHP", " ");
while ($tok !== false) {
    echo $tok . "\n";
    $tok = strtok(" ");
}

1️⃣7️⃣ substr_replace() — استبدال جزء من النص
echo substr_replace("abcdef", "XYZ", 2, 3);


النتيجة: abXYZf

🔥 القسم الرابع: دوال التعديل والتحويل (Modify & Transform)
1️⃣8️⃣ strtolower() — تحويل لحروف صغيرة
echo strtolower("HELLO");


hello

1️⃣9️⃣ strtoupper() — تحويل لحروف كبيرة
echo strtoupper("hello");


HELLO

2️⃣0️⃣ ucfirst() — أول حرف كبير
echo ucfirst("hello world");


Hello world

2️⃣1️⃣ ucwords() — أول حرف كبير من كل كلمة
echo ucwords("hello world");


Hello World

2️⃣2️⃣ trim() — إزالة المسافات من الطرفين
echo trim("  hi  ");

2️⃣3️⃣ rtrim() — يمين فقط
2️⃣4️⃣ ltrim() — يسار فقط
2️⃣5️⃣ str_pad() — ملء النص بطول معين
echo str_pad("7", 3, "0", STR_PAD_LEFT);


007

2️⃣6️⃣ str_repeat() — تكرار نص
echo str_repeat("Hi ", 3);


Hi Hi Hi

2️⃣7️⃣ str_replace() — استبدال مرة واحدة
echo str_replace("world", "PHP", "Hello world");

2️⃣8️⃣ str_ireplace() — استبدال بدون حساسية لحالة الأحرف

مع "WORLD" أو "world" سيعطي نفس النتيجة.

🔥 القسم الخامس: دوال مقارنة النصوص
2️⃣9️⃣ strcmp() — مقارنة نصوص بحساسية حالة الأحرف
echo strcmp("a", "A");

3️⃣0️⃣ strcasecmp() — بدون حساسية
3️⃣1️⃣ strnatcmp() — مقارنة طبيعية (10 < 2؟)
echo strnatcmp("file2", "file10");


النتيجة: file2 < file10 = -1

🔥 القسم السادس: دوال التشفير والترميز
3️⃣2️⃣ md5() — توليد MD5
echo md5("password");

3️⃣3️⃣ sha1() — توليد SHA1
echo sha1("password");

3️⃣4️⃣ base64_encode()
3️⃣5️⃣ base64_decode()
3️⃣6️⃣ bin2hex() — تحويل إلى HEX
3️⃣7️⃣ hex2bin() — عكسه
🔥 القسم السابع: دوال التنسيق المتقدم
3️⃣8️⃣ number_format() — تنسيق رقم كنص
echo number_format(12345.678, 2);


12,345.68

3️⃣9️⃣ sprintf() — تنسيق نص مع متغيرات
echo sprintf("My name is %s and I'm %d", "Alaa", 25);

4️⃣0️⃣ printf() — طباعة مع تنسيق
🔥 القسم الثامن: دوال التجزئة والتحليل
4️⃣1️⃣ parse_str() — تحويل Query String إلى مصفوفة
parse_str("a=1&b=2", $res);
print_r($res);

4️⃣2️⃣ addslashes() — إضافة \ قبل علامات الاقتباس
4️⃣3️⃣ stripslashes() — عكسها
4️⃣4️⃣ htmlspecialchars() — تحويل الرموز إلى HTML
echo htmlspecialchars("<h1>Hello</h1>");

4️⃣5️⃣ htmlentities()
4️⃣6️⃣ html_entity_decode()
🔥 القسم التاسع: دوال UTF-8 (مجموعة mbstring)

(تعمل مع النصوص العربية بشكل ممتاز)

4️⃣7️⃣ mb_strlen()
4️⃣8️⃣ mb_substr()
4️⃣9️⃣ mb_strtolower()
5️⃣0️⃣ mb_strtoupper()
5️⃣1️⃣ mb_strpos()

مثال:

echo mb_strlen("مرحبا");


النتيجة: 5 (دقيق جدًا)

🔥 القسم العاشر: دوال متفرّقة
5️⃣2️⃣ chunk_split() — تقسيم النص لأجزاء
echo chunk_split("ABCDEFGH", 2, "-");


AB-CD-EF-GH-

5️⃣3️⃣ wordwrap() — التفاف النص
5️⃣4️⃣ nl2br() — تحويل سطر جديد إلى <br>
5️⃣5️⃣ levenshtein() — المسافة بين كلمتين