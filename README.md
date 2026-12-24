# ayah-backgrounds

خلفيات فيديو **رأسية** صامتة لتطبيق «آية» — ١٠٨٠×١٩٢٠، ٦–٨ ثوانٍ، حلقة سلسة (crossfade)، بدون صوت.

- `manifest.json` — `file` · `name_ar` · `category` · `credit` · `source` · `license` · `license_url` · `width` · `height` · `duration_s` · `bytes`.
- الفئات: `dark` (الأكبر) · `nature` · `light` · `geometric`.
- كل المقاطع رأسية ٩:١٦ — مفيش أي مقطع أفقي في المستودع.

## الترخيص

- **Mixkit** — Mixkit Free License: مجاني للاستخدام التجاري، بدون نسبة إلزامية. https://mixkit.co/license/#videoFree
- **Pexels** — Pexels License: مجاني للاستخدام التجاري، بدون نسبة إلزامية. https://www.pexels.com/license/

الملفات أُعيد ترميزها (قصّ ٨ ثوانٍ + تحجيم ١٠٨٠×١٩٢٠ + بدون صوت + crossfade للحلقة) من الأصل؛ رابط الصفحة الأصلية في `source` لكل عنصر.

## الاستخدام

```js
const list = await (await fetch('https://samisaleh875-ai.github.io/ayah-backgrounds/manifest.json')).json();
const url  = 'https://samisaleh875-ai.github.io/ayah-backgrounds/' + list[0].file;
```
