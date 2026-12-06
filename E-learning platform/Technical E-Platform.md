
 نموذج **بنية تحتية جامعية متوسطة (Medium-to-Large University Infrastructure)**، لتشغيل منصة تعليمية.

 لكل أصل:

- **الكمية:** عدد الأجهزة أو الوحدات.
- **المواصفات:** السعة التخزينية، المعالج، الذاكرة، وسرعة الاتصال.
- **النظام المستخدم:** اسم النظام أو البرنامج المتوقع.
- **المزود:** اسم الشركة أو الخدمة الخارجية المقترحة.
- **الحالة التشغيلية:** كيف يعمل الأصل داخل المؤسسة، وما الخدمات التي يقدمها.


# **المواصفات الفنية والحالة التشغيلية المتوقعة لأصول منصة التعليم الإلكتروني**



| العنصر                       | الحجم التشغيلي المستهدف |
| ---------------------------- | ----------------------- |
| عدد الطلاب المسجلين          | 10,000 طالب             |
| عدد أعضاء هيئة التدريس       | 500 عضو                 |
| عدد المستخدمين المتزامنين    | 1,500 مستخدم            |
| عدد الخوادم الفيزيائية       | 4 خوادم                 |
| عدد أجهزة الموظفين           | 19 جهازاً               |
| عدد الموظفين التقنيين        | 7 موظفين                |
| سعة التخزين الأولية المقترحة | 150 تيرابايت تقريباً    |
| سرعة الإنترنت الأساسية       | 1 Gbps مستهدفة          |


## **أولاً: أنظمة التخزين وحفظ البيانات**

تحتوي المؤسسة على منظومة تخزين مركزية موزعة بين تخزين المحتوى التعليمي، وتخزين بيانات الطلاب، والنسخ الاحتياطي، وتتكون من:

**1. وحدات التخزين السحابية ومصفوفات التخزين (SAN / NAS):**

تمتلك المؤسسة وحدة تخزين مركزية من نوع NAS Enterprise بسعة خام تبلغ 120 تيرابايت، بسعة فعلية قابلة للاستخدام تبلغ نحو 85 تيرابايت بعد تطبيق RAID6 واحتساب المساحة المحجوزة، وتتكون من 12 قرصاً بسعة 10 تيرابايت لكل قرص.

تعمل الوحدة من خلال اتصال شبكي بسرعة 10GbE، وتُستخدم لحفظ المحاضرات المسجلة والكتب الإلكترونية والمواد التعليمية، مع تنظيم الملفات حسب الكليات والأقسام والمقررات الدراسية.

النظام المستخدم: TrueNAS Enterprise أو Synology DSM Enterprise.

الحالة التشغيلية المتوقعة: الوحدة تعمل بصورة مركزية، وتتيح لخوادم بث الفيديو والتطبيقات الوصول إلى الملفات التعليمية، مع مراقبة حالة الأقراص وإرسال تنبيهات عند حدوث أعطال.

**2. وحدات تخزين بيانات الطلاب:**

تحتوي المؤسسة على مساحة تخزين مستقلة بسعة خام تبلغ 20 تيرابايت، بسعة استخدام فعلية تقارب 14 تيرابايت بعد تطبيق RAID6، ومخصصة لقواعد بيانات الطلاب والسجلات الأكاديمية والدرجات والملفات الشخصية.

تعتمد هذه الوحدة على أقراص SSD Enterprise، مع تشفير البيانات أثناء التخزين باستخدام AES-256، والتحكم في الوصول من خلال صلاحيات محددة لخادم قواعد البيانات.

الحالة التشغيلية المتوقعة: التخزين متاح لخادم قواعد البيانات فقط من خلال شبكة الخوادم الداخلية، ولا يمكن لأجهزة الطلاب الشخصية الوصول إليه مباشرة.

**3. وحدة تخزين النسخ الاحتياطي (Backup Storage):**

تمتلك المؤسسة وحدة نسخ احتياطي مستقلة بسعة خام تبلغ 180 تيرابايت، توفر نحو 130 تيرابايت قابلة للاستخدام، وتعتمد على أقراص HDD Enterprise.

تُستخدم لحفظ نسخ يومية من قواعد بيانات الطلاب والملفات التعليمية والأنظمة، مع الاحتفاظ بنسخ أسبوعية وشهرية، وتطبيق سياسة الاحتفاظ بالنسخ لمدة 30 يوماً للنسخ اليومية و12 شهراً للنسخ الشهرية.

النظام المستخدم: Veeam Backup & Replication أو Bacula Enterprise، مع استخدام نسخ احتياطية غير قابلة للتعديل (Immutable Backups) ونسخة إضافية خارج مركز البيانات.

الحالة التشغيلية المتوقعة: تعمل النسخ الاحتياطية بصورة مجدولة، وتُراقب نتائجها يومياً، وتُجرى اختبارات دورية لاستعادة البيانات.

ملاحظة: السعات الفعلية هنا تقديرية، ويجب التمييز بين السعة الخام والسعة المتاحة بعد RAID والتهيئة.

## **ثانياً: الخوادم والأنظمة البرمجية**

تعتمد المؤسسة على أربعة خوادم فيزيائية موزعة حسب طبيعة الخدمات، مع استخدام تقنية المحاكاة الافتراضية لتشغيل عدد من الأنظمة على الخوادم المناسبة.

**الخادم الأول: خادم التطبيقات والأنظمة الإدارية**

[\[DELL\] PowerEdge R760 고성능 2U 랙 마운트 서버](https://images.openai.com/static-rsc-4/ShYkDqD7_ByOt3z-4vVFG_PGL0GURbbVu-mIT1vfAEz86WcTDFMk01z92Myb7oHeSph0CTOcua4IF6EVRjR4cJAPdbMIFDTWRo2z9FGBBWxClxmooNF_ThGgh6Ro4IaV0_AOX_oodly4zJnZpr85X7Xk3C-T-WZOJoXOgNohiRA?purpose=inline)

[dain2013.tistory.com](https://dain2013.tistory.com/145?utm_source=chatgpt.com)

| المواصفة            | القيمة                  |
| ------------------- | ----------------------- |
| الشركة المصنعة      | Dell PowerEdge          |
| الطراز المقترح      | R760                    |
| المعالج             | 2 × Intel Xeon Silver   |
| الأنوية             | 32 نواة إجمالاً تقريباً |
| الذاكرة             | 256 GB ECC RAM          |
| التخزين             | 2 × 1.92 TB SSD RAID1   |
| الشبكة              | 2 × 10GbE               |
| نظام التشغيل        | Ubuntu Server 24.04 LTS |
| المحاكاة الافتراضية | Proxmox VE              |

**الأنظمة المستضافة:**

- Nginx Web Server.
- Moodle LMS.
- Keycloak IAM.
- خدمات التطبيقات وواجهات API.

**الحالة التشغيلية المتوقعة:** يعمل الخادم على تشغيل الواجهة الرئيسية للمنصة ونظام إدارة التعلم والمصادقة، ويستقبل طلبات الطلاب والأساتذة، ويوزعها على الخدمات الداخلية المناسبة.

**الخادم الثاني: خادم قواعد البيانات**

[Supermicro SSG-631E-E1CR16H | smicro.pl](https://images.openai.com/static-rsc-4/_Hchd7tvwmcuHh9NVvU570Le-ROgPTWCUfyOkmdBraFsTg-4eclsp9hMVi2s5JfBcmTrMINFcwcn1z0lpwXpMbywmVzXwBsN3R1QAw__Ly3BauVayPRu1DvlFnhEgjbLnV43MWi_ieQphcQYkANy5g1-9NLhj_HzEjCYQspS09s?purpose=inline)

[smicro.pl](https://smicro.pl/supermicro-ssg-631e-e1cr16h-3?utm_source=chatgpt.com)

| المواصفة       | القيمة                     |
| -------------- | -------------------------- |
| الشركة المصنعة | Dell PowerEdge             |
| الطراز المقترح | R760                       |
| المعالج        | 2 × Intel Xeon Silver      |
| الأنوية        | 32 نواة إجمالاً تقريباً    |
| الذاكرة        | 256 GB ECC RAM             |
| التخزين        | 4 × 3.84 TB Enterprise SSD |
| RAID           | RAID10                     |
| الشبكة         | 2 × 10GbE                  |
| نظام التشغيل   | Ubuntu Server 24.04 LTS    |
| قاعدة البيانات | PostgreSQL 17              |

**الحالة التشغيلية المتوقعة:** يتولى الخادم معالجة استعلامات قواعد البيانات وتخزين بيانات الطلاب وأعضاء هيئة التدريس والدرجات والمقررات، مع تفعيل التشفير والتحكم في صلاحيات الاتصال، ومراقبة الأداء والنسخ الاحتياطي.

**الخادم الثالث: خادم بث ومعالجة الفيديو**

[NVIDIA H100: Redefining AI Infrastructure and Data Center Design](https://images.openai.com/static-rsc-4/WW2IzU8NaRVHs8tFL04JDbytqWIYrPxlUq26Er2RrtgaYCpcy00FmFKlDB1JD6DnIwNyrlDJIMk8aTrsxMh3wEUwdqo5PhZbHCj2we6C4TOVGSe38oxaaok9agx-E7Es-ZJv6iq1sJy9g3I_e4ImvKhI6q4ALLOKv9zkVPsmoV0?purpose=inline)

[linkedin.com](https://www.linkedin.com/pulse/nvidia-h100-redefining-ai-infrastructure-data-center-design-dionisio-owfle?utm_source=chatgpt.com)

| المواصفة       | القيمة                  |
| -------------- | ----------------------- |
| الشركة المصنعة | Dell PowerEdge          |
| الطراز المقترح | R760                    |
| المعالج        | 2 × Intel Xeon Silver   |
| الأنوية        | 32 نواة إجمالاً تقريباً |
| الذاكرة        | 256 GB ECC RAM          |
| بطاقة المعالجة | NVIDIA L4 24GB          |
| التخزين المؤقت | 2 × 3.84 TB NVMe        |
| الشبكة         | 2 × 10GbE               |
| نظام التشغيل   | Ubuntu Server 24.04 LTS |

**الأنظمة المستخدمة:**

- FFmpeg لمعالجة وضغط الفيديو.
- Nginx لتقديم ملفات البث.
- HLS لتوزيع الفيديو بجودات متعددة.

**الحالة التشغيلية المتوقعة:** يستقبل الخادم المحاضرات المسجلة من قسم الإنتاج والتصوير، ويعالجها إلى جودات متعددة، ثم يخزن ملفات البث ويقدمها للطلاب عند الطلب.

**الخادم الرابع: خادم الأمن والمراقبة والخدمات المساندة**

[CrowdStrike Falcon Plattform - Endpoint, Cloud und Identitätsschutz im Paket](https://images.openai.com/static-rsc-4/vSFmTVqZJEnXvkkR4YAsithEXKvn94lTt6PgqBFmaBC7Vw94UvW_Ctn7yr4mLrn7ci-vszNJICciqHYoVZM6mWDGPGNiAQPr0bzjfZLhudND4OZB0Lo1H5hWwLcsFZIJTMh9ZtDusPxW1Ub_a2ZSrUhSbKoAnwQEYQ9JQhdDPRs?purpose=inline)

[ad-hoc-news.de](https://www.ad-hoc-news.de/wirtschaft/produkte/crowdstrike-falcon-plattform-endpoint-cloud-und-identitaetsschutz-im/70020653?utm_source=chatgpt.com)

| المواصفة            | القيمة                  |
| ------------------- | ----------------------- |
| الشركة المصنعة      | Dell PowerEdge          |
| الطراز المقترح      | R760                    |
| المعالج             | 2 × Intel Xeon Silver   |
| الأنوية             | 32 نواة إجمالاً تقريباً |
| الذاكرة             | 256 GB ECC RAM          |
| التخزين             | 2 × 1.92 TB SSD RAID1   |
| الشبكة              | 2 × 10GbE               |
| نظام التشغيل        | Ubuntu Server 24.04 LTS |
| المحاكاة الافتراضية | Proxmox VE              |

**الأنظمة المستخدمة:**

- Wazuh SIEM.
- Prometheus.
- Grafana.
- Zabbix.
- خدمات تجميع وتحليل السجلات.

**الحالة التشغيلية المتوقعة:** يراقب الخادم حالة الخوادم والسويتشات وأجهزة الشبكة، ويجمع السجلات الأمنية، ويصدر تنبيهات عند اكتشاف محاولات الدخول غير المصرح بها أو الأنشطة غير الطبيعية.

**ملاحظة معمارية:** هذه مواصفات أولية وليست ضماناً للطاقة الاستيعابية. ينبغي اختبارها بحمل تجريبي. كما أن وجود أربعة خوادم لا يعني تلقائياً توافر عالياً؛ لذلك يجب توفير نسخ احتياطية، وتكرار قاعدة البيانات، وخطة استعادة، ومراعاة أن تعطل خادم واحد قد يؤثر في الخدمة التي يستضيفها.

## **ثالثاً: أنظمة إدارة المنصة والهوية والمراقبة**

| الأصل            | النظام المقترح   | الحالة التشغيلية المتوقعة            |
| ---------------- | ---------------- | ------------------------------------ |
| Web Server       | Nginx            | يستقبل طلبات الويب ويوجهها للتطبيقات |
| LMS              | Moodle 5.x       | يدير المقررات والاختبارات والمحاضرات |
| Database         | PostgreSQL 17    | يخزن بيانات الطلاب والمقررات         |
| IAM / SSO        | Keycloak         | يدير الحسابات وتسجيل الدخول الموحد   |
| SIEM             | Wazuh            | يجمع السجلات ويحلل التنبيهات الأمنية |
| Monitoring       | Zabbix + Grafana | يعرض حالة الخوادم والشبكة            |
| Video Processing | FFmpeg           | يعالج المحاضرات ويحول صيغ الفيديو    |
| Virtualization   | Proxmox VE       | يدير الآلات الافتراضية والخدمات      |

يمكن استخدام Keycloak كمزود هوية داخلي بدلاً من شراء خدمة مصادقة خارجية كاملة؛ فهو يدعم SSO وOpenID Connect وSAML.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.keycloak.org\&sz=32)

Keycloak+1



## **رابعاً: البنية التحتية للشبكة وأجهزة الربط**

تعتمد المؤسسة على شبكة داخلية بسرعات عالية، مع فصل الشبكات حسب الأقسام ومستويات الثقة، وربط مركز البيانات بمباني الجامعة.

**1. السويتش الرئيسي (Core Switch)**

[Buy Cisco C9500-48Y4C-A UK price](https://images.openai.com/static-rsc-4/DroKEX_GtRGAIGaCAa-SwyO7KEkritdYGeaj8K8R1GX7a6Hfd670kiOEUWraFL8hGxHlpy8Hc18a8qya9oXBf0I7nGaqkC6gDu5UvnI5RdQ3rEsfCkwABt1zvCIHYdt8nJ6CUBKuh5Z5pkX_UZRlpVxsOsMi59kw4baO9HtgV_0?purpose=inline)

[cloudappliances.co.uk](https://www.cloudappliances.co.uk/product/cisco-c9500-48y4c-a/?utm_source=chatgpt.com)

- الشركة المصنعة: Cisco.
- الطراز المقترح: Catalyst 9500.
- عدد المنافذ: 24 منفذاً بسرعة 10/25GbE بحسب التكوين.
- منافذ الربط: 40/100GbE بحسب الطراز.
- الوظيفة: ربط الخوادم والتخزين وسويتشات التوزيع.
- الحالة التشغيلية المتوقعة: يعمل كنقطة الربط المركزية للشبكة الداخلية، ويوجه حركة البيانات بين VLANs.

**2. سويتش قسم شؤون الطلاب والتسجيل (Distribution Switch)**

[Cisco C9300-48T-E 48 port data only, Network Essentials](https://images.openai.com/static-rsc-4/ioyKcfk5qHD-qvNH1txZDIvfqsff5aWkzkcmsd6Ja3oSxnsL3S6nnQzJ-yk0uT5gxl44OhC9bcHarM7AlTjOPqSY6LqTjfR9ZpDGei9D2y0oDlbnzyufiCc62cZ1G1E565bRyHPUOLAj5u9MQJAV0GAQ0rnfGn9bwImbFgWQr18?purpose=inline)

[switchcisco.vn](https://switchcisco.vn/san-pham/cisco-catalyst/Cisco-C9300-48T-E.html?utm_source=chatgpt.com)

- الشركة المصنعة: Cisco.
- الطراز المقترح: Catalyst 9300.
- عدد المنافذ: 48 منفذاً Gigabit Ethernet.
- منافذ الرفع: 10GbE.
- الوظيفة: ربط أجهزة موظفي التسجيل والقبول.
- الحالة التشغيلية المتوقعة: يوفر الاتصال بأجهزة الموظفين والأنظمة الإدارية، ويربط القسم بالسويتش الرئيسي.

**3. سويتش قسم أعضاء هيئة التدريس والإنتاج**

- الطراز المقترح: Cisco Catalyst 9300.
- عدد المنافذ: 48 منفذاً.
- سرعة المنافذ: 1GbE.
- منافذ الرفع: 10GbE.
- الحالة التشغيلية المتوقعة: يربط أجهزة أعضاء هيئة التدريس وأجهزة إنتاج وتصوير المحاضرات بالشبكة الداخلية.

**4. سويتش قسم الدعم الفني وإدارة الشبكات**

- الطراز المقترح: Cisco Catalyst 9300.
- عدد المنافذ: 48 منفذاً.
- سرعة المنافذ: 1GbE.
- منافذ الرفع: 10GbE.
- الحالة التشغيلية المتوقعة: يربط أجهزة مسؤولي الشبكات والأمن المعلوماتي بشبكة الإدارة المعزولة.

**5. نقاط الوصول اللاسلكية (Access Points)**

[Cisco Catalyst 9130AX Series Access Points – SourceIT](https://images.openai.com/static-rsc-4/flDHU4iqZrvJk8jUGMfPS_xhQaopeM1QiV899cezO9-S6mSdCdugsMCvbFKoMd-RY9fXP2snAIi2sTovgdaeRzBwyX09yUDlL96zWOtgHNYVB91TnZZwYc8o45F1OxZptwE2q-81LJ41xioNLrv0WmcGDUSMbplTfOIxYFLIQes?purpose=inline)

[sourceit.com.sg](https://sourceit.com.sg/products/cisco-catalyst-9130ax-series-access-points-c9130axi-s?utm_source=chatgpt.com)

- الشركة المصنعة: Cisco أو Aruba.
- الطراز المقترح: Cisco Catalyst 9120AX أو ما يعادله.
- العدد الافتراضي: 30 نقطة وصول.
- معيار الاتصال: Wi-Fi 6 (802.11ax).
- سرعة الاتصال النظرية: تصل إلى عدة جيجابت في الثانية بحسب الطراز والتكوين.
- نظام الإدارة: Cisco Wireless Controller أو Aruba Central.
- الحالة التشغيلية المتوقعة: توفر اتصالاً لاسلكياً للطلاب والأساتذة، مع شبكة SSID مستقلة للطلاب وأخرى للموظفين، وربط كل منها بشبكة VLAN مناسبة.

عدد نقاط الوصول النهائي يعتمد على مساحة المباني والكثافة الطلابية ونتائج مسح التغطية اللاسلكية.

## **خامساً: أجهزة الحماية والاتصالات**

**1. الراوتر الرئيسي (Core Router)**

[CCR2116-12G-4S+ — купить Маршрутизатор Mikrotik Cloud Core Router CCR2116-12G-4S+ — цена, отзывы и характеристики в НАГ | 055082](https://images.openai.com/static-rsc-4/6oDXUBRo9UrB2NkHOPpmHmAyqhgcx5Aku3-UdmsgyijIhtx-8vze_jYadB2HMwDvLaaOTyNfGcvsr2T39mbErYNaW40t2v6MAATgiUWRk1LKLrueUa95T1w0-IxxGRGI2mLwDji7uvHqF7AGDbuJII_Ome0TXuuT4FL8VfRgffw?purpose=inline)

- الشركة المصنعة: MikroTik.
- الطراز المقترح: CCR2116-12G-4S+.
- المعالج: 16 نواة.
- منافذ الشبكة: 12 × Gigabit و4 × 10GbE SFP+.
- النظام: RouterOS.

الحالة التشغيلية المتوقعة: يدير الاتصال بين شبكة الجامعة الداخلية ومزودي الإنترنت، ويوجه حركة المرور ويتيح استخدام اتصالين خارجيين مع إمكانية التحويل إلى الخط الاحتياطي عند تعطل الخط الأساسي.

**2. جدار الحماية (NGFW Firewall)**

[Fortinet FortiGate-200F - PROXNet](https://images.openai.com/static-rsc-4/qzcK2tbsuo_J9AbaNy2oRNW7LrTk3EjDTMFmW5aqzdbrv6dL06b4-zQT1MO0h-yS2hnJZm8Fe8W46-TvygW7ZZ6U5QDPgvXv6WZDRxn5CxtVIRb_u503MRHwu1RL3QSRxpx5BV9rE1dVYmx7gg49hIoBnxODLdUK_V5aL9miai8?purpose=inline)

- الشركة المصنعة: Fortinet.
- الطراز المقترح: FortiGate 200F أو طراز أحدث مكافئ.
- الوظائف: IPS، Application Control، Web Filtering، VPN، SSL Inspection.
- الإدارة: FortiOS.

الحالة التشغيلية المتوقعة: يعمل على فحص الاتصالات القادمة من الإنترنت، وحماية خوادم المنصة، ومنع الاتصالات غير المصرح بها، ومراقبة حركة البيانات بين الشبكات المختلفة.

**3. تقسيم الشبكة (VLANs)**

تعتمد المؤسسة على تقسيم الشبكة إلى النطاقات التالية:

| رقم VLAN | اسم الشبكة     | الاستخدام                      |
| -------- | -------------- | ------------------------------ |
| 10       | Servers        | خوادم التطبيقات                |
| 20       | Database       | قواعد بيانات الطلاب            |
| 30       | Administration | الإدارة والدعم الفني           |
| 40       | Staff          | أعضاء هيئة التدريس             |
| 50       | Students-BYOD  | أجهزة الطلاب الشخصية           |
| 60       | CCTV / IoT     | الأجهزة الطرفية الذكية إن وجدت |
| 70       | Management     | إدارة أجهزة الشبكة             |

الحالة التشغيلية المتوقعة: لكل شبكة نطاق عناوين IP مستقل، وتُطبق قواعد Firewall ACL للتحكم في الاتصالات. ولا يسمح لشبكة الطلاب بالاتصال المباشر بقواعد بيانات الطلاب أو شبكة إدارة الخوادم.

**4. كابلات الشبكة النحاسية**

- الكمية: 1,000 متر تقريباً.
- النوع: Cat6A.
- سرعة الاتصال: 1Gbps للأجهزة الطرفية، مع دعم 10Gbps ضمن المسافات والمعايير المعتمدة.
- الاستخدام: ربط الخوادم والسويتشات وأجهزة الموظفين ونقاط الوصول.
- الحالة التشغيلية المتوقعة: توفر اتصالاً سلكياً مستقراً داخل مركز البيانات والأقسام الإدارية.

**5. كابلات الألياف الضوئية (Fiber Optic)**

- النوع: Single Mode OS2.
- الاستخدام: الربط بين مباني الكليات ومركز البيانات.
- سرعة الربط المستهدفة: 10Gbps، مع قابلية الترقية إلى 25Gbps أو أكثر.
- الحالة التشغيلية المتوقعة: تشكل العمود الفقري للشبكة بين مباني الجامعة، وتدعم نقل البيانات والفيديو بسرعات عالية.

## **سادساً: سرعات الاتصال بالإنترنت والربط الخارجي**

تعتمد المؤسسة على اتصال إنترنت رئيسي واتصال احتياطي لتقليل انقطاع خدمات المنصة.

الاتصال الرئيسي المستهدف

**خط إنترنت مؤسسي مخصص**

# **1 Gbps**

سرعة تنزيل ورفع مستهدفة، ويفضل أن تكون متماثلة ومضمونة تعاقدياً.

- الخدمة المقترحة: YemenNet Enterprise / Dedicated Fiber.
- نوع الخدمة: Dedicated Internet Access.
- الحالة التشغيلية المتوقعة: يوفر الاتصال الأساسي للطلاب والأساتذة والخوادم والخدمات الخارجية.

الاتصال الاحتياطي المستهدف

**خط إنترنت مستقل**

# **500 Mbps**

سرعة مستهدفة، تخضع لتوفر الخدمة في موقع الجامعة.

- المزود المقترح: TeleYemen IDLA أو مزود ألياف مستقل آخر.
- نوع الخدمة: Dedicated Internet أو Fiber.
- الحالة التشغيلية المتوقعة: ينتقل جزء من الخدمات إلى الاتصال الاحتياطي عند تعطل الخط الرئيسي، وفق إعدادات التوجيه التلقائي.

بالنسبة للمزودين المحليين:

- TeleYemen: تقدم خدمة IDLA للاتصال المخصص، مع سرعات مضمونة تعاقدياً وفق الخدمة المتاحة.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://website.teleyemen.com.ye\&sz=32)

  IDLA+1



## **سابعاً: الأجهزة الطرفية للموظفين والإداريين**

**1. أجهزة قسم شؤون الطلاب والقبول**

[Refurbished Dell OptiPlex i7 16GB RAM Windows 11 Compact SFF Computer](https://images.openai.com/static-rsc-4/-pbhd9qwpweKd6vVjCSDqz4kA_RXuRtZNOz--KO-xeD5igoem7kkx72GOjRt_SiE-AD5ZH587n6Iez3SEKaEgBx9WuvpmX7BL6PHwCe91Sxd_3-_dUw1a8gOkaozY0Ruj6OowAlFwBGW6HJ_taBEoT0kUWgTgQeXejBQpzX5YAU?purpose=inline)

[discountelectronics.com](https://discountelectronics.com/refurbished-dell-optiplex-i7-windows-11-compact-sff-computer-eg/?utm_source=chatgpt.com)

- العدد: 10 أجهزة.
- الشركة المقترحة: Dell OptiPlex.
- المعالج: Intel Core i5 الجيل 13 أو أحدث.
- الذاكرة: 16GB DDR5.
- التخزين: 512GB NVMe SSD.
- نظام التشغيل: Windows 11 Pro.
- الحالة التشغيلية المتوقعة: تعمل الأجهزة على نظام التسجيل وإدارة بيانات الطلاب والوصول إلى التطبيقات الإدارية.

  **2. أجهزة قسم الإنتاج والتصوير**

[Компьютеры для Avid Media Composer — ПК для 4K/8K | DigitalRazor](https://images.openai.com/static-rsc-4/oOGdlxa2VOgjbWFWdtGLKQH6ZQl-5tIWGuSJ8IDLTuUGrF5jCPhmyWLHC_VMyHxt7L4GGhQwLLKXyvuhjUQAU_JKsfh8vSNmLNTdmiPEV0V-y9MJEQ1V_pJRGJSe2Qxa59sk0-8vCNwKho8MLmjir7gcgcxKyppII9MexxemXsk?purpose=inline)

[digital-razor.ru](https://digital-razor.ru/workstation/software/avid-media-composer/?utm_source=chatgpt.com)

- العدد: 5 أجهزة.
- المعالج: Intel Core i7 أو AMD Ryzen 7.
- الذاكرة: 32GB DDR5 قابلة للترقية إلى 64GB.
- بطاقة الرسومات: NVIDIA RTX 4060 8GB أو أعلى.
- التخزين: 1TB NVMe SSD + 2TB HDD.
- نظام التشغيل: Windows 11 Pro.
- البرامج: Adobe Premiere Pro أو DaVinci Resolve، وFFmpeg.
- الحالة التشغيلية المتوقعة: تستخدم في تسجيل المحاضرات وتحريرها ومعالجتها وإنتاج الملفات النهائية ورفعها إلى خادم بث الفيديو.

  **3. أجهزة قسم إدارة الشبكات وأمن المعلومات**

[Unsere Markenwelten | KLARSICHT IT](https://images.openai.com/static-rsc-4/ZrY6ETVGMy6tLj74-197R_bbxH3ZXojDUVJlW1s2lUwq1W16J6ZOJu78TPEo06iWO-iWsXjxtLxIkEh28lyFx9dJRAPbQ0rkCY6ZswASqbCegT8CV_Pu3c-ueEASVHmhSSe7JyVw73_8ziKWRmdoSlbcpowhL5rPpwpD_lpYCeg?purpose=inline)

[klarsicht-it.de](https://www.klarsicht-it.de/Landingpages/Markenwelt/?utm_source=chatgpt.com)

- العدد: 4 أجهزة.
- المعالج: Intel Core i7 أو AMD Ryzen 7.
- الذاكرة: 32GB DDR5.
- التخزين: 1TB NVMe SSD.
- نظام التشغيل: Ubuntu Desktop 24.04 LTS.
- البرامج: Wireshark، Nmap، OpenSSH، Zabbix Agent، أدوات إدارة الخوادم.
- الحالة التشغيلية المتوقعة: تستخدم في مراقبة الشبكة وإدارة الخوادم ومتابعة التنبيهات الأمنية وفحص الأنظمة المصرح بها، وترتبط بشبكة الإدارة المعزولة.

**إجمالي الأجهزة الطرفية: 19 جهاز كمبيوتر مكتبي.**

## **ثامناً: الاعتماديات والخدمات الخارجية (Third-Party Dependencies)**

ترتبط المؤسسة بعدد من الشركات والخدمات الخارجية التي توفر وظائف لا تستضيفها البنية الداخلية بصورة كاملة.

[Tải mẫu logo Cloudflare file vector AI, EPS, JPEG, SVG, PNG](https://images.openai.com/static-rsc-4/g54Zt-OvWXgtnfomi1yQ5xvnwkrkJxpz1J7KOQDO-zNOJhwYkjQQ9S9gtHctX4B0ro15qZ6RaJsFsqQmq2EzBgJTKNMrRdMfQ-u2rnD2QDnetLyk3Li5XlDoscldIbRsI-kWu6zgCVf86d-JCZw1PeOKID9HDhm8l7LL4Fl6q3s?purpose=inline)

**1. شبكة توصيل المحتوى (CDN)**

Cloudflare

- الخدمة: Cloudflare CDN وCloudflare Stream.
- الاستخدام: تسريع توزيع المحتوى وحماية الموقع من هجمات DDoS.
- الحالة التشغيلية المتوقعة: تمر طلبات المحتوى عبر شبكة Cloudflare، وتُقدم الفيديوهات عبر خدمة Stream عند اعتماد الاستضافة المرئية الخارجية، مع روابط مشاهدة موقعة للمحتوى المحمي.

تدعم Cloudflare Stream رفع الفيديو وترميزه وتخزينه وتوزيعه بجودات متكيفة.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://developers.cloudflare.com\&sz=32)

Cloudflare use cases+1



[موقع Cloudflare](https://www.cloudflare.com/?utm_source=chatgpt.com)

[YOUtelecom (@YemenOmanUnited) on X](https://images.openai.com/static-rsc-4/ECAdkpmHr6z-cQQmzK0xB6h6WENC6GaT_RQJOFl3QiPJT140MfsFh9fKRzklSeiS8C5A4gD9truZ3rg7kq9_AHWlQsaKwUPUp795uV0nXPTM70GN3YcB5_NTKvi6g4fFw51j6Rb8Liekz1DJZa5QMYRid2GYOcWKXCepq0EWOAY?purpose=inline)

**2. بوابة الرسائل النصية (SMS Gateway)**

YOU Telecom

- الخدمة: خدمة الرسائل الإشعارية للشركات (Bulk SMS).
- الاستخدام: إرسال رموز OTP للتحقق من هوية الطلاب.
- الحالة التشغيلية المتوقعة: ترسل المنصة طلبات الرسائل إلى بوابة المزود من خلال API، وتتابع نتائج التسليم.

تقدم YOU خدمة الرسائل الإشعارية للشركات. يجب الاتفاق معها على دعم OTP وتسجيل اسم المرسل وتوفر API مناسب.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.you.com.ye\&sz=32)

YOU Yemen Oman United telecommunication Company



[موقع YOU](https://www.you.com.ye/?utm_source=chatgpt.com)

[Telerivet - Crunchbase Company Profile & Funding](https://images.openai.com/static-rsc-4/QquLF2WB2Le4yTIqNfFW3iulCv31ckPNwL9kiMGzxXMhGOH55Hn1Z__ix6zDcd-LmlkwJQv35aAvNkAztGEy7gpw_pato3LZl2h5NpsQj_WeK54_xpVajhTLToN1JP-68LqKQh-sYJW1TvwwUiaD4C9vI2Ib4kYxeIJWBxwOErE?purpose=inline)

**بديل أو قناة احتياطية للرسائل**

Telerivet

- الخدمة: SMS Gateway API.
- الاستخدام: الربط مع شبكات الاتصالات المحلية لإرسال الرسائل.
- الحالة التشغيلية المتوقعة: توفر قناة إضافية لإرسال رسائل التحقق عند الحاجة، بعد اختبار التغطية والتسليم.

توضح Telerivet إمكانية الربط بشبكات يمن موبايل وسبأفون وYOU، بما في ذلك استخدام بوابة محلية.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.telerivet.com\&sz=32)

Telerivet



[موقع Telerivet](https://www.telerivet.com/?utm_source=chatgpt.com)

[Logo Let's Encrypt – Logos PNG](https://images.openai.com/static-rsc-4/7mgvW0F37q46xdgU1_oRajmd96OGDWueDZOnDd7iVxvjlnWSZLl7Btk4LXb0o08qyR9_jsqoJZDBD--_NtxYLoQ5RwCqUO6THyGZ-t3QvSAxv9INls-88FCmKsixiISaYv1b7ynrCFTl6YfhqLZcT3bGzzhCoKv1UXNp_ilMnEs?purpose=inline)

**3. مزود الشهادات الرقمية (Certificate Authority)**

Let's Encrypt

- الخدمة: شهادات SSL/TLS.
- أداة الإدارة: Certbot.
- البروتوكول: ACME.
- الحالة التشغيلية المتوقعة: تحصل خوادم الويب على شهادات HTTPS، ويتم تجديدها آلياً قبل انتهاء صلاحيتها.

توفر Let's Encrypt شهادات DV مجانية مع إمكانية التجديد الآلي.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://letsencrypt.org\&sz=32)

Let's Encrypt+1



[موقع Let's Encrypt](https://letsencrypt.org/?utm_source=chatgpt.com)

[Cisco Power Supply Blank For Ie5000 (RPSIE5000COVER=) | SuperWarehouse.com](https://images.openai.com/static-rsc-4/Xi1Ka2U16qwYuS0Pe4yIfaMQHWE1H4hk6CPy6PiInjiZOVziyq1t07OvTCj4xD8OzhxiWszyBwt_p4NrQFZX9h7yaNfBMJNtslaV1awPk_SW-C2TghUh73qNt-1ozY8ew3GvDspKP5l4klU343t50zyo2qQLWj8eg4SjegvaQvA?purpose=inline)

**4. مزود معدات الشبكة**

Cisco

- المعدات: Core Switch وDistribution Switch.
- الاستخدام: توفير معدات الشبكة والدعم والتحديثات.
- الحالة التشغيلية المتوقعة: تعتمد المؤسسة على معدات Cisco في ربط الشبكات وإدارة حركة البيانات.

  [موقع Cisco](https://www.cisco.com/?utm_source=chatgpt.com)

[Cybersecurity basata sull'IA e Sase - Partner Fortinet - Miriade](https://images.openai.com/static-rsc-4/PaqX3aRTvChAicWhdsVu_peXOzPMrkfbo0ttXjbFuC8yeWgls0JeNygzy4SCLj5Mozrd6owJVbsR3u9OI_QSbetXhm_Zu6mIMCDO2f1GnlXEHEBmJlzCES5Y3ePzYQKR6W1O2TurLG8_kJLxZG6x9a6HQQ-YO9HAb_v6CvTmYSs?purpose=inline)

**5. مزود حلول الحماية**

Fortinet

- المعدات: FortiGate NGFW.
- الاستخدام: حماية الشبكات والخوادم.
- الحالة التشغيلية المتوقعة: تعتمد المؤسسة على تراخيص الحماية والتحديثات الأمنية وخدمات الدعم بحسب الاشتراك.

  [موقع Fortinet](https://www.fortinet.com/?utm_source=chatgpt.com)


## **تاسعاً: الموارد البشرية والكادر التقني**

تضم المؤسسة فريقاً تقنياً مكوناً من سبعة موظفين، موزعين وفق التخصصات التالية:

| الوظيفة                | العدد | المؤهلات والمهارات المتوقعة                  | المسؤوليات التشغيلية                   |
| ---------------------- | ----- | -------------------------------------------- | -------------------------------------- |
| مهندس قواعد بيانات DBA | 1     | PostgreSQL، SQL، Linux، Backup               | إدارة قواعد البيانات والنسخ والاستعادة |
| مهندس شبكات وأنظمة     | 2     | CCNA/CCNP، Linux، VMware أو Proxmox          | إدارة الخوادم والشبكات                 |
| أخصائي أمن معلومات     | 1     | Security+، SIEM، Firewall، Incident Response | مراقبة الأمن والتحقيق في التنبيهات     |
| موظف دعم فني Helpdesk  | 3     | Windows، Linux، Networking، IT Support       | معالجة طلبات المستخدمين                |

**الحالة التشغيلية المتوقعة للموارد البشرية:**

- مهندس قواعد البيانات يتابع سلامة بيانات الطلاب، وأداء PostgreSQL، وعمليات النسخ والاستعادة.
- مهندسا الشبكات والأنظمة يتوليان مراقبة الخوادم والاتصالات وإدارة معدات الشبكة والتحديثات.
- أخصائي أمن المعلومات يتابع تنبيهات Wazuh، وسجلات Firewall، ومحاولات الدخول المشبوهة.
- موظفو الدعم الفني يستقبلون طلبات الطلاب والأساتذة ويعالجون مشكلات الحسابات والاتصال واستخدام المنصة.

## **عاشراً: الحالة التشغيلية المستهدفة للأصول**

هذا ملخص الحالة التي يُفترض أن تصل إليها الأصول بعد اكتمال التجهيز والتشغيل والاختبار.

| مجموعة الأصول          | العدد       | الحالة التشغيلية المستهدفة |
| ---------------------- | ----------- | -------------------------- |
| وحدات تخزين المحتوى    | 1           | تعمل ومتاحة                |
| تخزين بيانات الطلاب    | 1           | تعمل ومشفرة                |
| تخزين النسخ الاحتياطي  | 1           | يعمل والنسخ مجدولة         |
| الخوادم الفيزيائية     | 4           | تعمل                       |
| Web Server             | 1 خدمة      | نشطة                       |
| Media Server           | 1 خدمة      | نشطة                       |
| Database Server        | 1 خدمة      | نشطة                       |
| IAM / SSO              | 1 خدمة      | نشطة                       |
| LMS                    | 1 منصة      | متاحة                      |
| SIEM / Monitoring      | 1 منظومة    | نشطة                       |
| Core Switch            | 1           | يعمل                       |
| Distribution Switch    | 3           | تعمل                       |
| Access Points          | 30          | تعمل                       |
| Core Router            | 1           | يعمل                       |
| NGFW                   | 1           | يعمل                       |
| VLANs                  | 7 شبكات     | مفعلة                      |
| كابلات Cat6A           | 1,000 متر   | مستخدمة                    |
| Fiber Optic            | حسب المباني | متصل                       |
| أجهزة شؤون الطلاب      | 10          | تعمل                       |
| أجهزة الإنتاج والتصوير | 5           | تعمل                       |
| أجهزة إدارة الشبكات    | 4           | تعمل                       |
| خدمات خارجية           | 5 مجموعات   | متصلة                      |
| الكادر التقني          | 7 موظفين    | على رأس العمل              |

الحالة أعلاه هي الحالة المستهدفة  ، وليست نتيجة فحص فعلي للأجهزة أو إثباتاً بأن جميع الأصول متاحة حالياً.

## **الحادي عشر: متطلبات تشغيلية إضافية مهمة**


| الأصل الإضافي     | المواصفات المقترحة                   | الحالة التشغيلية المستهدفة                                 |
| ----------------- | ------------------------------------ | ---------------------------------------------------------- |
| UPS               | نظام طاقة غير منقطعة بقدرة 20–30 kVA | يحافظ على تشغيل الخوادم عند انقطاع الكهرباء لفترة انتقالية |
| مولد كهربائي      | قدرة 40–60 kVA وفق الحمل             | يوفر الطاقة الاحتياطية                                     |
| نظام تبريد        | وحدتا تبريد دقيق CRAC بتصميم احتياطي | يحافظ على درجة الحرارة المناسبة لمركز البيانات             |
| نظام إطفاء        | FM-200 أو Novec 1230 أو بديل معتمد   | حماية غرفة الخوادم من الحريق                               |
| نظام مراقبة مادي  | كاميرات CCTV ونظام دخول بالبطاقات    | مراقبة الوصول إلى مركز البيانات                            |
| خزائن Rack        | خزائن 42U                            | تنظيم الخوادم ومعدات الشبكة                                |
| نظام إدارة الطاقة | PDU مراقب                            | مراقبة استهلاك الطاقة وتوزيعها                             |

## **الثاني عشر: مؤشرات الأداء والتشغيل المستهدفة**

 لوصف المؤسسة بأنها تعمل بكفاءة، نحدد مؤشرات تشغيلية قابلة للقياس:

| المؤشر                          | القيمة المستهدفة        |
| ------------------------------- | ----------------------- |
| توافر المنصة                    | 99.9%                   |
| زمن استعادة الخدمة RTO          | أقل من 4 ساعات          |
| نقطة استعادة البيانات RPO       | 1 ساعة لقواعد البيانات  |
| النسخ الاحتياطي                 | يومي مع نسخ إضافية      |
| مراقبة الخوادم                  | 24/7                    |
| مراقبة السجلات الأمنية          | 24/7                    |
| تشفير اتصالات المنصة            | HTTPS / TLS 1.2 أو أحدث |
| اتصالات الخوادم الرئيسية        | 10GbE                   |
| الربط بين المباني               | 10Gbps مستهدف           |
| اختبار استعادة النسخ الاحتياطية | شهري                    |

## **التوزيع المعماري المقترح للمؤسسة**


[The Central University of Jharkhand](https://images.openai.com/static-rsc-4/0Fee4FiwfXEHbVZPLAQKg8aUTeutXzisqJ4az6mGdjS7I-XVlGJ1AaSvqsAps6hJTTTQnviRx8vs5pofHD_qf9Dkb4uAfENqW0xR6bDCYNGm09IQuPRDful8IAwpXB5FgHBzfPtFyU3R4Kiqxv6RNdWoD7riXOGUFlrSCa2_kNE?purpose=inline)

[cuj.ac.in](https://cuj.ac.in/Technical_cell.php?utm_source=chatgpt.com)

canvas

🖥️

🏢

🎓

🔐

Use two fingers to move the map

Use ctrl + scroll to zoom the map

مركز البياناتInformation servicesمفتوح

قسم شؤون الطلاب3.0•Academic department

قسم أعضاء هيئة التدريس والإنتاج4.0•Collegeمغلق

قسم إدارة الشبكات والأمن4.2•Public university

## **النتيجة النهائية**

بهذا التصور أصبحت لدينا مؤسسة جامعية افتراضية تمتلك:

- أربعة خوادم فعلية بمواصفات مؤسسية.
- نحو 150 تيرابايت من التخزين التشغيلي والاحتياطي الموزع.
- شبكة داخلية بسرعات 10GbE وعمود فقري ضوئي.
- اتصال إنترنت رئيسي مستهدف 1Gbps واتصال احتياطي 500Mbps.
- 19 جهاز كمبيوتر للموظفين.
- 30 نقطة وصول لاسلكية.
- منظومة IAM وLMS وSIEM ومراقبة.
- مزودو خدمات محددون بالاسم.
- سبعة موظفين تقنيين.
- بنية طاقة وتبريد وحماية مادية لمركز البيانات.

