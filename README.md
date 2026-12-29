Last updated: 2026-12-02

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
| `سلسلة_مرتبة` | `collections.OrderedDict` | دالة |
| `صف_انتظار` | `collections.deque` | دالة |
| `صف_انتظار_محدود` | `collections.deque` | دالة |
| `صف_مسمى` | `collections.namedtuple` | دالة |
| `عد_عناصر` | `collections.Counter` | دالة |
| `قاموس_افتراضي` | `collections.defaultdict` | دالة |

## الملفات

- `apl-library.json` — إعدادات المكتبة اللي مدير الحزم بيقراها.
- `collections_funcs.py` — كود المكتبة.
- `LICENSE` — رخصة PSF-2.0 زي APL وبايثون.

## الرخصة

كود الربط والكلمات العربية هنا ملك APL ومترخّص PSF-2.0، زي APL وبايثون.

المكتبة بتستدعي وحدات من مكتبة Python القياسية، والحقوق هناك لمؤسسة Python وبرخصة PSF.
