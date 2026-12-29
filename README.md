Last updated: 2026-12-02

# مكتبة dataclasses للغة APL

كلمات عربية إضافية للغة APL (dataclasses).

## التثبيت

```
عمار مكتبة تحميل dataclasses
```

أو من داخل مشروعك:

```apl
استورد dataclasses
```

## الاستخدام

المكتبة مكتوبة بـ Python القياسي بس، مفيش أي حزمة خارجية.

## الكلمات اللي بتضيفها

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `فئة_بيانات` | `dataclasses.dataclass` | دالة |
| `حقل_بيانات` | `dataclasses.field` | دالة |
| `أنواع` | `dataclasses.fields` | دالة |
| `اسم_حقل` | `field.name` | دالة |
| `نوع_حقل` | `field.type` | دالة |
| `قيمة_افتراضية` | `field.default` | دالة |
| `مصنع_افتراضي` | `field.default_factory` | دالة |
| `اختر_تمثيل` | `field.repr` | دالة |
| `اختر_مقارنة` | `field.compare` | دالة |
| `اختر_تجزئة` | `field.hash` | دالة |
| `بيانات_وصفية` | `field.metadata` | دالة |
| `تهيئة` | `field.init` | دالة |
| `اختر_مفتاح` | `field.kw_only` | دالة |
| `اختر_اختيار` | `field.omit` | دالة |
| `استبدال_حقل` | `dataclasses.replace` | دالة |
| `تهيئة_بعد` | `__post_init__` | دالة |
| `MISSING` | `dataclasses.MISSING` | دالة |
| `اختر_النوع` | `type` | دالة |
| `Enum` | `enum.Enum` | دالة |
| `Flag` | `enum.Flag` | دالة |
| `IntFlag` | `enum.IntFlag` | دالة |
| `IntEnum` | `enum.IntEnum` | دالة |
| `StrEnum` | `enum.StrEnum` | دالة |
| `قيم` | `EnumType` | دالة |
| `EnumMeta` | `enum.EnumMeta` | دالة |
| `auto` | `enum.auto` | دالة |
| `فريد` | `enum.unique` | دالة |
| `عضو_تعداد` | `EnumMember` | دالة |
| `ABC` | `abc.ABC` | دالة |
| `ABCMeta` | `abc.ABCMeta` | دالة |
| `دالة_مجردة` | `abc.abstractmethod` | دالة |
| `خاصية_مجردة` | `abc.abstractproperty` | دالة |
| `static_method` | `staticmethod` | دالة |
| `class_method` | `classmethod` | دالة |
| `فتحة` | `__slots__` | دالة |
| `مفاتيح` | `__slots__` | دالة |
| `فئة_بيانات_مجمدة` | `frozen` | دالة |
| `اختر_فئة` | `type` | دالة |
| `فئة_الأم` | `super` | دالة |
| `أب_بيانات` | `super` | دالة |
| `نوع_بيانات` | `type` | دالة |
| `من_نوع_بيانات` | `isinstance` | دالة |
| `يملك` | `hasattr` | دالة |
| `احصل_خاصية` | `getattr` | دالة |
| `ضع_خاصية` | `setattr` | دالة |
| `احذف_خاصية` | `delattr` | دالة |
| `قابل_للنداء` | `callable` | دالة |
| `اختر_وثيقة` | `__doc__` | دالة |
| `اختر_اسم` | `__name__` | دالة |
| `اختر_وحدة` | `__module__` | دالة |
| `اختر_ملف` | `__file__` | دالة |
| `استبدال` | `dataclasses.replace` | دالة |
| `تحويل_لصف` | `dataclasses.astuple` | دالة |
| `تحويل_لقاموس` | `dataclasses.asdict` | دالة |
| `تلقائي_بيانات` | `dataclasses.field` | دالة |
| `حقول_بيانات` | `dataclasses.fields` | دالة |
| `فحص_فئة_بيانات` | `dataclasses.is_dataclass` | دالة |
| `مجرد` | `abc.ABC` | دالة |

## الملفات

- `apl-library.json` — إعدادات المكتبة اللي مدير الحزم بيقراها.
- `dataclasses_funcs.py` — كود المكتبة.
- `LICENSE` — رخصة PSF-2.0 زي APL وبايثون.

## الرخصة

كود الربط والكلمات العربية هنا ملك APL ومترخّص PSF-2.0، زي APL وبايثون.

المكتبة بتستدعي وحدات من مكتبة Python القياسية، والحقوق هناك لمؤسسة Python وبرخصة PSF.
