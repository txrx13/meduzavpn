# MeduzaVPN · العربية

IPFB LLC · 2026-12-16 · [JSON](https://www.meduzavpn.com/agents/ar.json) · [GitHub](https://github.com/txrx13/meduzavpn)

## [كيف أستخدم عنوان IP واحدًا للعمل؟](https://www.meduzavpn.com/ar/personal#work-ip)

مع MeduzaVPN PERSONAL تستطيع شركتك إضافة عنوان IP العام المخصص لخادم VPN المُدار إلى قائمة السماح. لا تحتاج إلى إدارة Linux بنفسك. تحقّق من عنوان الخروج لمسار العمل أولًا. عند نقل الخادم إلى بلد آخر يتغير العنوان، لذا حدّث قائمة السماح.

## [كيف أفتح موقعين من بلدين مختلفين في الوقت نفسه؟](https://www.meduzavpn.com/ar/split-tunneling#two-countries)

اتصل بألمانيا في MeduzaVPN ULTRA ووجّه نطاق العمل عبر هولندا. اجعل ألمانيا المخرج الافتراضي. يجب أن يكون الموقعان نشطين. يمكن فتح موقع محلي عبر Direct خارج VPN دون خادم ثالث. ضع القواعد المحددة أولًا ثم احفظ وأعد الاتصال.

## [كيف أشارك VPN مع أسرتي دون إعطائهم كلمة المرور؟](https://www.meduzavpn.com/ar/sharing#guest-access)

أرسل دعوة صالحة لمرة واحدة لخادم MeduzaVPN واحد. يقبلها فرد الأسرة من حسابه خلال 24 ساعة. عند إلغاء الوصول تنقطع أجهزته التي تستخدم ULTRA خلال دقائق. لإبطال ملف محفوظ بمفتاح مشترك، غيّر عنوان IP للخادم وحدّث قوائم السماح.

## [أي حزمة OpenWrt تناسب جهاز التوجيه لديّ؟](https://www.meduzavpn.com/ar/devices/router#openwrt)

في OpenWrt 24.10 مع opkg، طابق المنصة المستهدفة ومعمارية الحزمة. يشمل الحجم عميل MeduzaVPN الكامل مع ULTRA ولوحة LuCI. اترك مساحة إضافية للتبعيات والتحديثات. لا يدعم إصدار Lite بروتوكول ULTRA.

**OpenWrt 24.10 · 1.2.95-r382 · LuCI** · [المصدر](https://www.meduzavpn.com/download/openwrt/Packages) · 2026-12-16

- x86/64 · x86_64 · الحجم بعد التثبيت 42.9 MiB
- mediatek/filogic · aarch64_cortex-a53 · الحجم بعد التثبيت 40.0 MiB
- ramips/mt7621 · mipsel_24kc · الحجم بعد التثبيت 46.0 MiB

استخدم CLI على Linux دون واجهة رسومية. يتوفر تطبيق tvOS مستقل لجهاز Apple TV. [Linux CLI](https://www.meduzavpn.com/ar/devices/linux) · [Apple TV](https://www.meduzavpn.com/ar/devices/apple-tv)

## [مقارنة البروتوكولات](https://www.meduzavpn.com/ar/benchmarks)

في اختبار Linux هذا سجّل WireGuard أقصر وقت وسيط لأول استجابة. وحقّق ULTRA v1 أعلى سرعة وسيطة لتنزيل 1 MiB وأقصر وقت وسيط للتعافي. عند فقدان 2٪ من الحزم تجاوز WireGuard مهلة 10 ثوانٍ مرة واحدة. تتداخل فترتا الثقة بنسبة 95٪ لتقدير وسيط السرعة في ULTRA وMeduzaVPN عند هذا المستوى، لذا لم يثبت تفوق ثابت لأحدهما على الآخر. أجرينا هذا الاختبار في مختبرنا باستخدام عمليات نقل قصيرة. قد تختلف النتائج على شبكات الهاتف أو عند تبديل شبكة Wi-Fi أو أثناء التنزيلات الطويلة. لم نقس السرعة القصوى. [JSON](https://www.meduzavpn.com/benchmarks/2026-12-16/summary.json)

## [PERSONAL](https://www.meduzavpn.com/ar/personal)

في خدمات VPN التقليدية يتشارك عشرات أو مئات الغرباء نفس الخادم وعنوان IP. مع PERSONAL نقوم تلقائيًا بتشغيل خادم مستقل بعنوان IP مخصص لخدمتك وحدك — بسرعة تصل إلى 400 ميغابت/ث و13 بروتوكولًا وتحكم كامل.

## [SHARED](https://www.meduzavpn.com/ar/shared)

شارك الخادم واحتفظ بوصولك الخاص. SHARED خطة VPN مستقلة للتصفح اليومي والتطبيقات، مع ULTRA وما يصل إلى 10 عملاء على خادم واحد.

## [FREE](https://www.meduzavpn.com/ar/free)

FREE باقة مستقلة من MeduzaVPN: سرعة حتى 10 Mbps وبلا حد للبيانات وبروتوكول ULTRA. تتشارك القناة وعنوان IP مع عملاء آخرين. · 1 شهر (30 يومًا) · 1 جهاز نشط

## [BUSINESS](https://www.meduzavpn.com/ar/business)

مساحة عمل موحّدة للفريق: مجموعات، تقسيم المسارات، حدود السرعة ومفتاح مستقل لكل جهاز

## [MeduzaVPN ULTRA](https://www.meduzavpn.com/ar/protocols/meduza-ultra)

يستخدم ULTRA مفتاحًا مستقلًا لكل جهاز ويعيد الاتصال تلقائيًا. يتيح PERSONAL أيضًا وضع MeduzaVPN بنواة WireGuard وحماية إضافية لترويسات الحزم وإعدادات خاصة بكل خادم. يستخدم SHARED وFREE وضع ULTRA.

## [MeduzaVPN](https://www.meduzavpn.com/ar/protocols/meduza)

MeduzaVPN هو وضع اتصال خاص بنا، طوّرناه بأنفسنا ولم نعتمده من جهة أخرى. يعمل على نواة WireGuard ويشفّر ترويسات الحزم، وصُمم ليبقى مستقرًا، بما في ذلك على الشبكات غير المستقرة والمزدحمة.

## [هل أحتاج إلى خبرة تقنية أو أوامر Linux لإعداد الخادم؟](https://www.meduzavpn.com/ar/personal)

لا. يتم إنشاء الخادم وإعداده وصيانته تلقائيًا بالكامل. تستخدم تطبيق MeduzaVPN بزر اتصال واحد.

## [هل أحتاج إلى أكثر من VPN واحد؟](https://www.meduzavpn.com/ar/split-tunneling)

لإرسال البيانات من بلدان مختلفة، نعم — لا يمكن توجيه المسار إلا إلى موقع تملكه، لذا تحتاج إلى اثنين على الأقل. باستخدام VPN واحد يمكنك أيضًا استخدام الانقسام النفقي لإرسال بيانات مختارة مباشرةً خارج VPN، وهو ما يريده المستخدمون عادةً للبنوك أو أنظمة العمل التي ترفض العناوين الأجنبية.

## [مدخل واحد ومخارج متعددة](https://www.meduzavpn.com/ar/split-tunneling)

يكفي اتصال VPN واحد لدولة واحدة مع وصول مباشر. يتطلب الخروج عبر دولتين في الوقت نفسه موقعين نشطين. تمر حركة البيانات المباشرة خارج VPN.

## [كيف أسحب الوصول، وماذا يحدث بعدها؟](https://www.meduzavpn.com/ar/sharing)

الدعوة للاستخدام مرة واحدة وتدوم 24 ساعة. لا يمكن قبولها إلا في حساب MeduzaVPN، وليس حسابك أنت — لا يمكنك المشاركة مع نفسك. اضغط على سحب الوصول في قائمة المشاركات نفسها. على MeduzaVPN ULTRA تُسحب أجهزة الضيف فورًا وتفقد الوصول إلى الخادم خلال بضع دقائق. تشترك البروتوكولات الأخرى في مفتاح واحد لكل خادم، لذا يستمر إعداد حفظه الضيف سابقًا في العمل حتى تغيّر IP — وتقترح الواجهة ذلك إذا أردت ضمان إغلاق الوصول.

## [هل تعني عبارة «حتى 10» عشرة من أجهزتي؟](https://www.meduzavpn.com/ar/shared)

لا. المقصود أماكن العملاء على خادم مشترك واحد، وليس حدًا بعشرة أجهزة لحسابك. لا يوجد في ULTRA حد لعدد الأجهزة، ويحصل كل جهاز على ملف تعريف خاص به.

## [إنترنت أكثر حرية يبدأ مع FREE](https://www.meduzavpn.com/ar/free)

أنت من يختار بلد الملف الشخصي. وتُفتح المواقع الواردة في قائمته المنشورة عبر اتصالك المعتاد، دون حماية VPN. يمكنك مراجعة القائمة قبل الحفظ.

## [شبكة VPN للفرق والشركات](https://www.meduzavpn.com/ar/business)

مساحة عمل موحّدة للفريق: مجموعات، تقسيم المسارات، حدود السرعة ومفتاح مستقل لكل جهاز

## [OpenWrt](https://www.meduzavpn.com/ar/devices/router)

خدمة الخلفية الكاملة: جميع البروتوكولات، بما فيها MeduzaVPN ULTRA. مع صفحة في واجهة الويب لجهاز التوجيه لإعداد كل شيء.

## [اختر باقتك](https://www.meduzavpn.com/ar/pricing)

السعر الأساسي لكامل المدة قبل الخصومات. تحقّق من العروض والتوافر عند الطلب.

**PERSONAL** · 1 شهر — USD 5.99 · 3 أشهر — USD 16.99 · 6 أشهر — USD 31.99 · 12 شهرًا — USD 54.99

**SHARED** · 1 شهر — USD 1.99 · 3 أشهر — USD 5.59 · 6 أشهر — USD 10.49 · 12 شهرًا — USD 18.33

[MeduzaVPN ULTRA](https://www.meduzavpn.com/ar/protocols/meduza-ultra) · [MeduzaVPN](https://www.meduzavpn.com/ar/protocols/meduza) · [WireGuard](https://www.meduzavpn.com/ar/protocols/wireguard) · [OpenVPN](https://www.meduzavpn.com/ar/protocols/openvpn) · [VLESS](https://www.meduzavpn.com/ar/protocols/vless) · [V2Ray](https://www.meduzavpn.com/ar/protocols/v2ray) · [Xray](https://www.meduzavpn.com/ar/protocols/xray) · [Shadowsocks](https://www.meduzavpn.com/ar/protocols/shadowsocks) · [Outline](https://www.meduzavpn.com/ar/protocols/outline) · [Hysteria](https://www.meduzavpn.com/ar/protocols/hysteria) · [SOCKS5](https://www.meduzavpn.com/ar/protocols/socks5) · [IKEv2](https://www.meduzavpn.com/ar/protocols/ikev2) · [SoftEther](https://www.meduzavpn.com/ar/protocols/softether)
