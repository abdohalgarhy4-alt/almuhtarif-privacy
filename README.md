<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>سياسة الخصوصية — تطبيق المحترف (Al-Muhtarif)</title>
  <style>
    :root {
      --bg: #0f1115;
      --card: #171a21;
      --text: #eef1f5;
      --muted: #a6b0bf;
      --gold: #f5b800;
      --border: #282e3b;
    }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, "Segoe UI", Tahoma, Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.8;
      padding: 24px 16px;
    }
    .container {
      max-width: 820px;
      margin: 0 auto;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 28px 24px;
    }
    h1 {
      margin: 0 0 8px;
      font-size: 1.7rem;
      color: var(--gold);
    }
    .meta {
      color: var(--muted);
      font-size: 0.92rem;
      margin-bottom: 24px;
      border-bottom: 1px solid var(--border);
      padding-bottom: 14px;
    }
    h2 {
      font-size: 1.15rem;
      margin: 22px 0 8px;
      color: var(--gold);
    }
    ul {
      margin: 6px 0 12px;
      padding-right: 20px;
    }
    li {
      margin-bottom: 6px;
    }
    .box {
      background: rgba(245, 184, 0, 0.08);
      border-right: 4px solid var(--gold);
      padding: 12px 14px;
      border-radius: 8px;
      margin-top: 18px;
      font-size: 0.95rem;
    }
    code {
      direction: ltr;
      unicode-bidi: embed;
      background: #0d1016;
      padding: 2px 6px;
      border-radius: 6px;
      font-size: 0.88em;
    }
  </style>
</head>
<body>
  <main class="container">
    <h1>سياسة الخصوصية — تطبيق المحترف (Al-Muhtarif)</h1>
    <div class="meta">آخر تحديث: 22 ديسمبر 2026 &bull; الجهة المطورة: Mr. Abdelrahim / سنتر التفوق</div>

    <p>
      توضح هذه السياسة كيفية تعامل تطبيق <strong>المحترف (Al-Muhtarif)</strong> مع البيانات التي يُدخلها المعلم أو إدارة السنتر التعليمي، وكيفية حمايتها عند الاستخدام المحلي أو عبر المزامنة السحابية.
    </p>

    <h2>1. البيانات التي يعالجها التطبيق</h2>
    <ul>
      <li><strong>بيانات الحساب والمصادقة:</strong> معرّف المستخدم الفريد (<code>uid</code>) وبيانات تسجيل الدخول المعتمدة عبر Firebase Authentication لعزل حساب كل مستخدم.</li>
      <li><strong>البيانات التعليمية والإدارية:</strong> المجموعات، المواعيد الأسبوعية، أسماء الطلاب، أرقام الهواتف، سجلات الحضور والغياب، المستحقات، المدفوعات، والمصروفات التشغيلية.</li>
      <li><strong>الملفات التصديرية:</strong> نسخ احتياطية بصيغة <code>JSON</code> ينشئها المستخدم يدويًا أو عبر المزامنة.</li>
    </ul>

    <h2>2. التخزين والمزامنة السحابية</h2>
    <ul>
      <li>يُخزِّن التطبيق البيانات محليًا على الجهاز لضمان العمل دون انقطاع.</li>
      <li>عند تفعيل النسخ الاحتياطي السحابي، تُنقل البيانات عبر اتصال مشفر (<code>HTTPS/TLS</code>) إلى قاعدة بيانات <strong>Firebase Realtime Database</strong> داخل مسار مخصص للمستخدم فقط (<code>almuhtarif/users/&lt;uid&gt;/backups</code>).</li>
    </ul>

    <h2>3. عدم المشاركة والإعلانات</h2>
    <ul>
      <li>لا يبيع التطبيق أي بيانات ولا يشاركها مع شبكات إعلانية أو وسطاء بيانات خارجيين.</li>
      <li>إرسال رسائل التذكير عبر واتساب أو طباعة التقارير يتم حصريًا بمبادرة مباشرة من المستخدم.</li>
    </ul>

    <h2>4. الأمان والاحتفاظ وحذف البيانات</h2>
    <ul>
      <li>تُقيَّد القراءة والكتابة السحابية بقواعد أمان تشترط التحقق من هوية المستخدم وتطابق <code>auth.uid</code>.</li>
      <li>يمكن للمستخدم تعديل أو حذف السجلات أو إعادة ضبط التطبيق محليًا، كما يمكنه طلب حذف الحساب والنسخة السحابية المرتبطة به عبر البريد الإلكتروني الرسمي للدعم.</li>
    </ul>

    <div class="box">
      <strong>التواصل وطلبات حذف البيانات:</strong>
      لأي استفسار أو طلب حذف بيانات، يُرجى مراسلتنا عبر: <code>abdohalgarhy4@gmail.com</code> (استبدل هذا البريد ببريدك الرسمي قبل النشر).
    </div>
  </main>
</body>
</html>
