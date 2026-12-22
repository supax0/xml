<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# إكس إم إل

**قراءة XML أحداثا أو شجرة**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

**العربية** · [English](docs/en/README.md)

</div>

<div dir="rtl">

طريقتان لقراءة XML 1.0: حدثا بعد حدث دون بناء شجرة، أو شجرة يبحث فيها وتكتب ثانية.

## الميزات

- التحقق من سلامة البنية، بنوع كل خطأ وموضعه
- العناصر والسمات والنصوص وCDATA والتعليقات وتعليمات المعالجة
- البحث بالاسم والوصول إلى السمات وجمع النص
- آمنة مع الوثائق غير الموثوقة: لا توسع الكيانات المعلنة في الوثيقة ولا تجلب

## التثبيت

باستعمال [سوباكس](https://github.com/sultan-language/supax)، من دليل المشروع:

<div dir="ltr">

```sh
supax add xml
```

</div>

## الوحدات

| الوحدة | الاسم الإنجليزي | المحتوى |
|---|---|---|
| `إكس_إم_إل.قارئ` | `xml.reader` | القراءة أحداثا |
| `إكس_إم_إل.وثيقة` | `xml.document` | الشجرة والبحث فيها وكتابتها |

## ملاحظات

- لا تتحقق الحزمة من الوثائق بمخطط ولا بنوع وثيقة.
- تبقى بادئات فضاءات الأسماء جزءا من الاسم.

## الترخيص

[MIT](LICENSE)

</div>
