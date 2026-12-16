# MeduzaVPN · اردو

IPFB LLC · 2026-12-16 · [JSON](https://www.meduzavpn.com/agents/ur.json) · [GitHub](https://github.com/txrx13/meduzavpn)

## [کام کے لیے ایک ہی IP کیسے استعمال کروں؟](https://www.meduzavpn.com/ur/personal#work-ip)

MeduzaVPN PERSONAL کے زیر انتظام سرور کا مخصوص عوامی IP آپ کی کمپنی اجازت یافتہ فہرست میں شامل کر سکتی ہے۔ آپ کو Linux خود نہیں سنبھالنا پڑتا۔ پہلے کام کے راستے کا خارجی IP دیکھیں۔ سرور کا ملک بدلنے پر IP بدل جاتا ہے، اس لیے فہرست اپ ڈیٹ کریں۔

## [دو ویب سائٹس ایک ہی وقت میں الگ ملکوں سے کیسے کھولوں؟](https://www.meduzavpn.com/ur/split-tunneling#two-countries)

MeduzaVPN ULTRA میں جرمنی سے جڑیں اور کام کے ڈومین کی ٹریفک نیدرلینڈز سے گزاریں۔ باقی ٹریفک جرمنی سے گزرے گی۔ دونوں مقامات فعال ہونے چاہییں۔ مقامی سائٹ کے لیے تیسرے سرور کے بغیر Direct کے ذریعے VPN سے باہر براہ راست رابطہ رکھیں۔ مخصوص قواعد پہلے رکھیں، محفوظ کریں اور دوبارہ جڑیں۔

## [پاس ورڈ دیے بغیر گھر والوں کو VPN کیسے دوں؟](https://www.meduzavpn.com/ur/sharing#guest-access)

ایک MeduzaVPN سرور کا ایک بار استعمال ہونے والا دعوت نامہ بھیجیں۔ گھر کا فرد 24 گھنٹوں میں اپنے اکاؤنٹ سے قبول کرے۔ رسائی واپس لینے پر اس کے ULTRA آلات چند منٹ میں منقطع ہو جاتے ہیں۔ مشترکہ کلید والا محفوظ پروفائل بند کرنے کے لیے سرور کا IP بدلیں اور اجازت یافتہ IP کی فہرست بھی تازہ کریں۔

## [میرے راؤٹر کے لیے کون سا OpenWrt پیکیج مناسب ہے؟](https://www.meduzavpn.com/ur/devices/router#openwrt)

opkg والے OpenWrt 24.10 کے لیے ہدف اور پیکیج کا آرکیٹیکچر ملائیں۔ سائز میں ULTRA والا مکمل MeduzaVPN کلائنٹ اور LuCI پینل شامل ہیں۔ اضافی پیکیجز اور اپ ڈیٹس کے لیے مزید جگہ رکھیں۔ Lite میں ULTRA شامل نہیں۔

**OpenWrt 24.10 · 1.2.95-r382 · LuCI** · [ماخذ](https://www.meduzavpn.com/download/openwrt/Packages) · 2026-12-16

- x86/64 · x86_64 · تنصیب کے بعد سائز 42.9 MiB
- mediatek/filogic · aarch64_cortex-a53 · تنصیب کے بعد سائز 40.0 MiB
- ramips/mt7621 · mipsel_24kc · تنصیب کے بعد سائز 46.0 MiB

گرافیکل انٹرفیس کے بغیر Linux پر CLI استعمال کریں۔ Apple TV کی الگ tvOS ایپ ہے۔ [Linux CLI](https://www.meduzavpn.com/ur/devices/linux) · [Apple TV](https://www.meduzavpn.com/ur/devices/apple-tv)

## [پروٹوکول کا موازنہ](https://www.meduzavpn.com/ur/benchmarks)

اس Linux ٹیسٹ میں پہلے جواب تک وقت کی وسطانی قدر WireGuard کے لیے سب سے کم تھی۔ ULTRA v1 میں 1 MiB ڈاؤن لوڈ کی وسطانی رفتار سب سے زیادہ اور بحالی کے وقت کی وسطانی قدر سب سے کم تھی۔ 2 فیصد نقصان پر WireGuard نے ایک بار 10 سیکنڈ میں جواب نہیں دیا۔ اس سطح پر ULTRA اور MeduzaVPN کی وسطانی رفتار کے 95 فیصد تخمینی وقفے ایک دوسرے سے ملتے ہیں۔ کسی ایک کی مستقل برتری ثابت نہیں ہوئی۔ یہ مختصر منتقلی کا ہمارا اپنا لیبارٹری ٹیسٹ ہے۔ موبائل نیٹ ورک، وائی فائی کی تبدیلی اور طویل ڈاؤن لوڈ کے نتائج مختلف ہو سکتے ہیں۔ زیادہ سے زیادہ رفتار نہیں ناپی گئی۔ [JSON](https://www.meduzavpn.com/benchmarks/2026-12-16/summary.json)

## [PERSONAL](https://www.meduzavpn.com/ur/personal)

عام VPN میں درجنوں یا سینکڑوں اجنبی ایک ہی سرور اور IP ایڈریس شیئر کرتے ہیں۔ PERSONAL میں ہم صرف آپ کی سروس کے لیے الگ سرور اور مخصوص IP خودکار طور پر تیار کرتے ہیں — 400 Mbps تک رفتار، 13 پروٹوکولز اور مکمل کنٹرول کے ساتھ۔

## [SHARED](https://www.meduzavpn.com/ur/shared)

سرور شیئر کریں، رسائی اپنی رکھیں۔ SHARED روزمرہ براؤزنگ اور ایپس کے لیے ایک الگ VPN پلان ہے، جس میں ULTRA اور ایک سرور پر زیادہ سے زیادہ 10 صارفین ہوتے ہیں۔

## [FREE](https://www.meduzavpn.com/ur/free)

FREE MeduzaVPN کا الگ پلان ہے: 10 Mbps تک رفتار، ڈیٹا کی کوئی حد نہیں اور ULTRA پروٹوکول۔ آپ چینل اور IP ایڈریس دوسرے صارفین کے ساتھ بانٹتے ہیں۔ · 1 ماہ (30 دن) · 1 فعال ڈیوائس

## [BUSINESS](https://www.meduzavpn.com/ur/business)

مرکزی ٹیم ورک اسپیس: گروپس، split tunneling، رفتار کی حد اور ہر ڈیوائس کی الگ کلید

## [MeduzaVPN ULTRA](https://www.meduzavpn.com/ur/protocols/meduza-ultra)

ULTRA ہر آلے کے لیے الگ کلید استعمال کرتا ہے اور خودکار طور پر دوبارہ جڑ جاتا ہے۔ PERSONAL میں WireGuard پر مبنی MeduzaVPN موڈ بھی ہے جس میں پیکٹ ہیڈر کا اضافی تحفظ اور ہر سرور کی الگ ترتیبات ہیں۔ SHARED اور FREE میں ULTRA استعمال ہوتا ہے۔

## [MeduzaVPN](https://www.meduzavpn.com/ur/protocols/meduza)

MeduzaVPN ہمارا اپنا کنکشن موڈ ہے، کہیں اور سے اپنانے کی بجائے خود تیار کیا۔ یہ WireGuard کی بنیاد پر چلتا ہے، پیکٹ ہیڈرز کو انکرپٹ کرتا ہے اور مستحکم رہنے کے لیے بنا ہے، غیر مستحکم اور مصروف نیٹ ورکس پر بھی۔

## [کیا سرور سیٹ اپ کرنے کے لیے تکنیکی مہارت یا Linux کمانڈز کی ضرورت ہے؟](https://www.meduzavpn.com/ur/personal)

نہیں۔ سرور کی تیاری، کنفیگریشن اور دیکھ بھال مکمل طور پر خودکار ہے۔ آپ MeduzaVPN ایپ کو صرف ایک بٹن سے استعمال کرتے ہیں۔

## [کیا مجھے ایک سے زیادہ VPN درکار ہیں؟](https://www.meduzavpn.com/ur/split-tunneling)

مختلف ممالک سے ٹریفک نکالنے کے لیے ہاں — راستہ صرف اپنے موجودہ مقام کی طرف ہو سکتا ہے، اس لیے کم از کم دو چاہیے۔ ایک VPN سے بھی منتخب ٹریفک براہ راست، VPN سے باہر، بھیج سکتے ہیں؛ بینکنگ یا کام کے غیر ملکی ایڈریس مسترد کرنے والے نظاموں کے لیے عموماً یہی مطلوب ہے۔

## [ایک داخلہ، متعدد خروج](https://www.meduzavpn.com/ur/split-tunneling)

ایک ملک اور براہ راست رسائی کے لیے ایک VPN کافی ہے۔ بیک وقت دو ممالک کے لیے دو فعال مقامات درکار ہیں۔ براہ راست ٹریفک VPN سے نہیں گزرتی۔

## [رسائی کیسے منسوخ کروں، اور پھر کیا ہوگا؟](https://www.meduzavpn.com/ur/sharing)

دعوت ایک بار استعمال ہوتی ہے اور 24 گھنٹے رہتی ہے۔ صرف MeduzaVPN اکاؤنٹ میں قبول ہو سکتی ہے، اپنے اکاؤنٹ میں نہیں — خود سے شیئر نہیں کر سکتے۔ اسی شیئر فہرست میں منسوخ کریں دبائیں۔ MeduzaVPN ULTRA میں مہمان کی ڈیوائسز فوراً منسوخ ہو جاتی ہیں اور چند منٹ میں سرور تک رسائی کھو دیتی ہیں۔ دوسرے پروٹوکولز کی فی سرور مشترکہ کلید ہے، اس لیے مہمان کی محفوظ کنفیگریشن IP بدلنے تک چلتی ہے — یقینی طور پر رسائی بند کرنی ہو تو انٹرفیس یہی آپشن دیتا ہے۔

## [کیا «زیادہ سے زیادہ 10» کا مطلب میری دس ڈیوائسز ہے؟](https://www.meduzavpn.com/ur/shared)

نہیں۔ اس سے مراد ایک مشترکہ سرور پر صارفین کی جگہیں ہیں، آپ کے اکاؤنٹ پر دس ڈیوائسز کی حد نہیں۔ ULTRA میں ڈیوائسز کی تعداد کی کوئی حد نہیں؛ ہر ڈیوائس کو اپنا پروفائل ملتا ہے۔

## [زیادہ آزاد انٹرنیٹ FREE سے شروع ہوتا ہے](https://www.meduzavpn.com/ur/free)

پروفائل کا ملک آپ خود منتخب کرتے ہیں۔ اس کی شائع شدہ فہرست والی ویب سائٹس آپ کے معمول کے کنکشن سے کھلتی ہیں، VPN کے تحفظ کے بغیر۔ محفوظ کرنے سے پہلے فہرست دیکھی جا سکتی ہے۔

## [ٹیموں اور کمپنیوں کے لیے VPN](https://www.meduzavpn.com/ur/business)

مرکزی ٹیم ورک اسپیس: گروپس، split tunneling، رفتار کی حد اور ہر ڈیوائس کی الگ کلید

## [OpenWrt](https://www.meduzavpn.com/ur/devices/router)

مکمل ڈیمَن: ہر پروٹوکول، MeduzaVPN ULTRA سمیت۔ ساتھ راؤٹر کے ویب انٹرفیس میں سب ترتیب دینے کا صفحہ۔

## [اپنا پلان منتخب کریں](https://www.meduzavpn.com/ur/pricing)

رعایت سے پہلے پوری مدت کی بنیادی قیمت۔ آرڈر کے وقت موجودہ پیشکشیں اور دستیابی دیکھیں۔

**PERSONAL** · 1 ماہ — USD 5.99 · 3 ماہ — USD 16.99 · 6 ماہ — USD 31.99 · 12 ماہ — USD 54.99

**SHARED** · 1 ماہ — USD 1.99 · 3 ماہ — USD 5.59 · 6 ماہ — USD 10.49 · 12 ماہ — USD 18.33

[MeduzaVPN ULTRA](https://www.meduzavpn.com/ur/protocols/meduza-ultra) · [MeduzaVPN](https://www.meduzavpn.com/ur/protocols/meduza) · [WireGuard](https://www.meduzavpn.com/ur/protocols/wireguard) · [OpenVPN](https://www.meduzavpn.com/ur/protocols/openvpn) · [VLESS](https://www.meduzavpn.com/ur/protocols/vless) · [V2Ray](https://www.meduzavpn.com/ur/protocols/v2ray) · [Xray](https://www.meduzavpn.com/ur/protocols/xray) · [Shadowsocks](https://www.meduzavpn.com/ur/protocols/shadowsocks) · [Outline](https://www.meduzavpn.com/ur/protocols/outline) · [Hysteria](https://www.meduzavpn.com/ur/protocols/hysteria) · [SOCKS5](https://www.meduzavpn.com/ur/protocols/socks5) · [IKEv2](https://www.meduzavpn.com/ur/protocols/ikev2) · [SoftEther](https://www.meduzavpn.com/ur/protocols/softether)
