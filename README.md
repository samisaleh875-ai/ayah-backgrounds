# ayah-backgrounds

خلفيات فيديو صامتة لتطبيق «آية» — مقاطع قصيرة (٦–٨ ثوانٍ)، عرض ١٠٨٠، حلقة سلسة، بدون صوت.

- `manifest.json` — قائمة الخلفيات: `file` · `name_ar` · `category` · `credit` (+ المصدر والترخيص والأبعاد والمدة والحجم).
- الملفات في الجذر بنفس الأسماء المذكورة في المانيفست.
- الفئات: `dark` · `nature` · `light` · `geometric`.

## الترخيص

كل المقاطع من **Mixkit** بترخيص **Mixkit Free License** — مجاني للاستخدام التجاري وغير التجاري، **بدون نسبة إلزامية**.
https://mixkit.co/license/#videoFree

الملفات هنا أُعيد ترميزها (قصّ + تصغير إلى ١٠٨٠ + بدون صوت) من الأصل؛ الاسم الأصلي ورابط الصفحة مذكورين في `credit` و`source` بكل عنصر.

## الاستخدام

```js
const list = await (await fetch('https://samisaleh875-ai.github.io/ayah-backgrounds/manifest.json')).json();
const url  = 'https://samisaleh875-ai.github.io/ayah-backgrounds/' + list[0].file;
```
