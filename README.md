# مكتبة collections للغة APL

كلمات عربية إضافية للغة APL (collections).

## التثبيت

```
عمار مكتبة تحميل collections
```

أو من داخل مشروعك:

```apl
استورد collections
```

## الاستخدام

المكتبة مكتوبة بـ Python القياسي بس، مفيش أي حزمة خارجية.

## الكلمات اللي بتضيفها

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `عداد` | `collections.Counter` | دالة |
| `قائمة_مزدوجة` | `collections.deque` | دالة |
| `عنصر_أكثر` | `collections.Counter.most_common` | دالة |

## الملفات

- `apl-library.json` — إعدادات المكتبة اللي مدير الحزم بيقراها.
- `collections_funcs.py` — كود المكتبة.
- `LICENSE` — رخصة PSF-2.0 زي APL وبايثون.

## الرخصة

PSF-2.0. المكتبة دي مكتوبة لـ APL، وAPL نفسها مبنية على Python ومرخّصة بنفس رخصة Python.
