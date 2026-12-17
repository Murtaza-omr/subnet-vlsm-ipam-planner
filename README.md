# مخطّط الشبكات الفرعية VLSM وIPAM | Subnet VLSM & IPAM Planner

**المبرمج مرتضى / Programmer Mortada** — هندسة كمبيوتر · شبكات / Computer Engineering · Networks

🔗 **المعاينة الحية / Live preview:** https://murtaza-omr.github.io/subnet-vlsm-ipam-planner/

## العربية

أداة تخطيط عناوين IPv4 حقيقية بالكامل في المتصفح، من نوع أدوات مهندسي الشبكات المنتشرة في أمريكا وأوروبا والنادر بالعربية:

- **مخطّط VLSM:** شبكة أساسية CIDR + عدد أجهزة كل قسم/VLAN + نمو مستقبلي % + اتفاقية بوابة + خيار /31 (RFC 3021). يُخصَّص لكل قسم أصغر بلوك يكفيه على حدوده الثنائية، من الأكبر للأصغر.
- **لوحة تحكم بارزة:** 8 مؤشرات حقيقية (عناوين الأساس، مخصّصة، حرة، استغلال، شبكات فرعية، كفاءة، أكبر بلوك حر، أجهزة IPAM) + خريطة عناوين حية + رسم دائري وأشرطة متحركة + سجل أحداث.
- **مساحة حرة** مفككة إلى بلوكات CIDR حقيقية، وتنبيه صريح بالأقسام التي لا تتسع.
- **حاسبة شبكة فرعية:** شبكة/بث/قناع/قناع عكسي/نطاق/ثنائي ملوّن/نوع عنوان + تقسيم متساوٍ FLSM.
- **كاشف تداخل:** فحص كل زوج من شبكات CIDR قبل ربط VPN أو دمج فروع.
- **جرد IPAM:** تسجيل الأجهزة وعناوينها مع ربط تلقائي بالشبكة الفرعية وكشف التكرار والخروج عن الخطة وعناوين الشبكة/البث/البوابة.
- **تصدير** CSV/JSON، نسخ الخطة، حفظ/استرجاع سيناريو على الجهاز.
- **صابونة AI** 🔴 مساعد داخل المشروع يجيب عن خطتك الحالية من بياناتك الفعلية، وأسئلة عامة عبر خدمة صابونة — دون أي مفتاح API منك.
- ثنائي اللغة عربي RTL / إنجليزي LTR، تصميم زجاجي حديث بأنيميشن وأيقونات متحركة، يعمل على الهاتف.

**الصدق:** أداة تخطيط حسابية؛ لا تكتشف أجهزة حية ولا تقرأ راوترك. كل بياناتك تبقى على جهازك.

### طريقة الاستخدام
1. أدخل الشبكة الأساسية التي تملكها فعلياً (مثل `192.168.10.0/24`).
2. عدّل جدول الأقسام: الاسم وعدد الأجهزة الحقيقي وVLAN اختياري، واضبط نسبة النمو والبوابة.
3. راجع لوحة التحكم وخريطة العناوين وجدول التخصيص والمساحة الحرة.
4. صدّر CSV/JSON للتوثيق، وسجّل أجهزتك في تبويب IPAM.
5. قبل دمج شبكات أو ربط VPN، الصقها في كاشف التداخل.

## English

A fully real in-browser IPv4 address-planning tool, of the kind network engineers use across the US and Europe, rare in Arabic:

- **VLSM planner:** base CIDR + per-department/VLAN device counts + growth % + gateway convention + optional /31 (RFC 3021). Each department gets the smallest fitting block on its binary boundary, largest first.
- **Prominent dashboard:** 8 real indicators (base addresses, allocated, free, utilization, subnets, efficiency, largest free block, IPAM devices) + live address map + animated donut/bars + event log.
- **Free space** decomposed into real CIDR blocks, with explicit warnings for departments that do not fit.
- **Subnet calculator:** network/broadcast/mask/wildcard/range/colored binary/address type + equal FLSM split.
- **Overlap detector:** every pair of CIDR networks checked before a VPN or branch merge.
- **IPAM inventory:** register devices and addresses with auto subnet matching and duplicate / out-of-plan / network-broadcast-gateway flagging.
- **Export** CSV/JSON, copy plan, save/restore scenario on-device.
- **Sabouna AI** 🔴 in-project assistant answering about your current plan from your actual data, plus general questions via the Sabouna service — no API key from you.
- Bilingual Arabic RTL / English LTR, modern glass design with animation and animated icons, phone-friendly.

**Honesty:** a planning calculator; it does not discover live devices or read your router. All your data stays on your device.

### How to use
1. Enter the base network you actually own (e.g. `192.168.10.0/24`).
2. Edit the department table: name, real device count, optional VLAN; set growth and gateway.
3. Review the dashboard, address map, allocation table and free space.
4. Export CSV/JSON for documentation; register devices in the IPAM tab.
5. Before merging networks or joining a VPN, paste them into the overlap detector.

---
**المبرمج مرتضى / Programmer Mortada**
