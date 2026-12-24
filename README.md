<div dir="rtl">

# نظام أتمتة تقييمات الموظفين

**دراسة حالة · مشروع شخصي · شهد أحمد**

نظام يدير دورة تقييم أداء الموظفين من أولها إلى آخرها، بأدوات Microsoft 365 فقط (Excel وPower Automate وOutlook)، ودون اشتراكات إضافية. يمكن تكييفه لأي جهة تتابع تقييمات موظفيها، مهما كان مجالها.

**[افتح الصفحة التفاعلية ←](https://claude.ai/artifact/MD4w5wr8JJ9gEq8tbxSbDZ)**

[![عرض النظام](poster_v2.jpg)](https://claude.ai/artifact/MD4w5wr8JJ9gEq8tbxSbDZ)

## المشكلة

متابعة التقييمات كانت يدوية بالكامل: حساب موعد كل تقييم، وإرسال طلب لكل مدير، وتذكيره، ثم استلام الملف وحفظه وتسجيله. ومع زيادة عدد الموظفين صار الإجراء يعتمد على الذاكرة أكثر من النظام.

## القصة

بدأت الفكرة خلال برنامج تمهير (ستة أشهر، يناير – يوليو 2026) مع زميلتي أسماء، وكانت هي المسؤولة عن التقييمات. ابتكرنا معًا نموذج **التأريخ**: تسجيل موعد مستقبلي لكل موظف، سواء آخر يوم في فترة التجربة أو ذكرى المباشرة للتقييم السنوي. صممتُ معادلات Excel، وساعدت أسماء في مراجعتها وتصحيح أخطائها. ومع بداية فترة التجربة في أغسطس 2026 انتقلت إلى Power Automate، واكتمل النظام في ديسمبر 2026.

## ماذا يفعل النظام

| المرحلة | ما يحدث |
|---|---|
| حساب الموعد | يُحسب تاريخ الاستحقاق من تاريخ المباشرة، وموعد الإرسال قبله بتسعين يومًا |
| طلب التقييم | يُرسل لكل مدير طلب واحد بجدول يضم موظفيه |
| التذكير | تذكير تلقائي كل سبعة أيام، بحد أقصى ثلاث مرات |
| الاستلام والأرشفة | يُحفظ الرد في مجلد الموظف ويُحدَّث السجل |
| الاعتماد | طلب اعتماد بأزرار داخل البريد، مع مسار للرفض وإعادة الإرسال |
| التأريخ | يُسجَّل موعد التقييم القادم تلقائيًا |
| تنبيه الاستحقاق | تنبيه قبل الموعد بسبعة أيام وثلاثة، وفي يومه، ثم يوميًا عند التأخر |

## محتويات المستودع

| المسار | المحتوى |
|---|---|
| `Flow1/2/3_*.zip` | التدفقات الثلاثة بصيغة حزمة Power Automate |
| `Evaluation_System_Portfolio.xlsx` | ملف Excel بخمسة شيتات: لوحة التحكم، قاعدة الموظفين، سجل التقييمات، سجل الردود، التأريخ |
| `*.jpg` | صورة الغلاف ولقطات التشغيل |

> جميع البيانات في هذا المستودع **وهمية**، والعناوين بصيغة `example.com`. لا يحتوي على أي بيانات حقيقية لجهة أو موظفين.

## من التشغيل الفعلي

لقطات من اختبار النظام في بيئة العمل (ديسمبر 2026)، مع إخفاء العناوين وأسماء الأقسام وتفاصيل الجهة. بيانات الموظفين في الاختبار وهمية.

<p>
<img src="1_reminder.jpg" alt="إيميل التذكير التلقائي" width="420">
<img src="2_due_alert.jpg" alt="تنبيه الاستحقاق اليومي" width="420">
<img src="3_needs_review.jpg" alt="رد يحتاج مراجعة يدوية" width="420">
<img src="4_flow2.jpg" alt="التدفق الثاني داخل Power Automate" width="420">
</p>

## الاختبار

اختُبر النظام تجريبيًا على ثمانية سيناريوهات ونجحت كلها: الإرسال لكل مدير، والتذكير الدوري، والتوقف بعد ثلاثة تذكيرات، والاستلام والأرشفة، والاعتماد والتأريخ، والرفض ثم إعادة الإرسال، والملف غير المطابق، وتنبيه الاستحقاق.

## التشغيل

1. ارفع ملف Excel إلى OneDrive for Business أو SharePoint.
2. في Power Automate اختر **Import → Import Package (Legacy)** وارفع ملفات Flow الثلاثة.
3. اربط الاتصالات (Excel Online (Business) وOffice 365 Outlook وOneDrive for Business)، ثم اختر ملف Excel في خطوات الجدول.
4. استبدل عناوين `example.com` بالعناوين الفعلية.

## حدود الحل

يناسب الجهات الصغيرة والمتوسطة. لا يربط التقييم بالأهداف والرواتب كما تفعل أنظمة الموارد البشرية، ويحتاج عند تطبيقه مالكًا ثانيًا ونقله إلى SharePoint حتى لا يرتبط بشخص واحد.

وهو نموذج أولي (Proof of Concept) نجح في الاختبار التجريبي ولم يُعتمد كنظام تشغيلي. ولتحويله إلى تطبيق إنتاجي يحتاج: بريدًا مشتركًا للقسم، ونقل الملفات إلى SharePoint، ومالكًا ثانيًا وتوثيقًا للتشغيل، ومراجعة من تقنية المعلومات، وقد يحتاج مع الأحجام الكبيرة قاعدة بيانات بدل Excel.

## ما تعلمته

- **فهم الإجراء قبل الأداة:** نموذج التأريخ جاء من واقع المتابعة اليومية للتقييمات، لا من قالب جاهز.
- **أصغر حل أولًا:** بدأ النظام بملف يحسب المواعيد، ثم أُضيف الإرسال والتذكير والاعتماد، مع اختبار كل مرحلة.
- **الاستثناءات جزء من التصميم:** المدير الذي لا يرد، والملف الخاطئ، والرفض وإعادة الإرسال.
- **الأدوات المتاحة قد تكفي:** لا اشتراك جديد ولا برمجة.

</div>

---

# Employee Evaluations Automation

**Case study · Personal project · Shahad Ahmed**

A system that runs the full employee appraisal cycle using only Microsoft 365 tools (Excel, Power Automate and Outlook), with no extra subscriptions. It can be adapted to any organisation that tracks employee appraisals, whatever its sector.

**[Open the interactive page →](https://claude.ai/artifact/MD4w5wr8JJ9gEq8tbxSbDZ)**

## The problem

Appraisal follow-up was entirely manual: working out each due date, emailing every manager, chasing them, then saving and logging each returned file. As headcount grew, the process relied on memory rather than a system.

## The story

The idea started during the Tamheer programme (six months, January to July 2026) with my colleague Asmaa, who handled appraisals at the time. Together we created the **dating** model: recording a future date for each employee, either the last day of probation or the start-date anniversary for the annual review. I designed the Excel formulas, and Asmaa helped review them and fix their errors. When my probation period began in August 2026, I moved the process to Power Automate, and the system was completed in December 2026.

## What it does

| Stage | What happens |
|---|---|
| Due date | Calculated from the start date; the request goes out 90 days before |
| Request | One email per manager with a table of their employees |
| Reminders | Automatic every seven days, up to three times |
| Receipt and archiving | The reply is saved to the employee's folder and the log is updated |
| Approval | Approval buttons inside the email, with a reject and resubmit path |
| Dating | The next appraisal date is recorded automatically |
| Due-date alerts | Seven and three days before, on the day, then daily while overdue |

## Repository contents

| Path | Contents |
|---|---|
| `Flow1/2/3_*.zip` | The three flows as Power Automate packages |
| `Evaluation_System_Portfolio.xlsx` | Excel workbook with five sheets: dashboard, employees, appraisal log, replies log, dating |
| `*.jpg` | Poster and test-run screenshots |

> All data in this repository is **fictional**, and addresses use `example.com`. It contains no real organisation or employee data.

## From the real test runs

Screenshots from testing the system in the workplace (December 2026), with addresses, department names and organisation details hidden. The employee data in the tests is fictional. See the `.jpg` files.

## Testing

Eight trial test scenarios, all passed: request per manager, periodic reminder, stop after three reminders, receipt and archiving, approval and dating, rejection then resubmission, unmatched file, and due-date alert.

## Setup

1. Upload the Excel file to OneDrive for Business or SharePoint.
2. In Power Automate choose **Import → Import Package (Legacy)** and upload each of the three Flow files.
3. Connect Excel Online (Business), Office 365 Outlook and OneDrive for Business, then select the workbook in the table steps.
4. Replace the `example.com` addresses with real ones.

## Limits

Suited to small and mid-sized organisations. It does not link appraisals to goals and pay as HR systems do, and once deployed it needs a second owner and a move to SharePoint so it does not depend on one person.

It is a proof of concept that passed trial testing and was not adopted as a production system. Moving to production would need a shared team mailbox, files on SharePoint, a second owner and run documentation, an IT review, and at large volumes possibly a database instead of Excel.

## What I learned

- **The process before the tool:** the dating model came from day-to-day appraisal work, not a template.
- **Smallest solution first:** a workbook that calculated dates came first, then sending, reminders and approval, each stage tested.
- **Exceptions are part of the design:** the manager who never replies, the wrong file, rejection and resubmission.
- **Existing tools can be enough:** no new subscription and no code.

---

**Tools:** Power Automate · Excel · Outlook · Microsoft 365
