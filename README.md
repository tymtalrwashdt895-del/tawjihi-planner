<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>مخطط التوجيهي الذكي - الأردن</title>
  <style>
    :root {
      --bg: #fff5f8;
      --surface: #ffffff;
      --surface-alt: #ffeaf1;
      --text: #2a1822;
      --muted: #7a5869;
      --primary: #d81b60;
      --primary-soft: #fce4ec;
      --primary-dark: #ad1457;
      --border: #f8bbd0;
      --success: #16a34a;
      --warn: #d97706;
      --danger: #dc2626;
      --radius: 16px;
    }

    body[data-theme="boys"] {
      --bg: #f2f7ff;
      --surface: #ffffff;
      --surface-alt: #e6f0ff;
      --text: #132238;
      --muted: #52698a;
      --primary: #1d63ed;
      --primary-soft: #dbeafe;
      --primary-dark: #1447b0;
      --border: #bfdbfe;
    }

    body[data-theme="night"] {
      --bg: #111622;
      --surface: #1a2234;
      --surface-alt: #243049;
      --text: #f1f5f9;
      --muted: #94a3b8;
      --primary: #38bdf8;
      --primary-soft: #1e293b;
      --primary-dark: #0284c7;
      --border: #334155;
    }

    * {
      box-sizing: border-box;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    }

    body {
      margin: 0;
      background: var(--bg);
      color: var(--text);
      padding: 14px;
      line-height: 1.55;
    }

    .app {
      max-width: 980px;
      margin: 0 auto;
      display: grid;
      gap: 14px;
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 16px;
    }

    .header-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
    }

    h1 {
      margin: 0;
      font-size: 1.35rem;
    }

    h2 {
      margin: 0 0 10px;
      font-size: 1.1rem;
    }

    h3 {
      margin: 0 0 6px;
      font-size: 1rem;
    }

    .muted {
      color: var(--muted);
      font-size: 0.9rem;
      margin: 4px 0 0;
    }

    .row {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      align-items: center;
    }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 12px;
    }

    .grid-3 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(185px, 1fr));
      gap: 10px;
    }

    input,
    select,
    textarea {
      width: 100%;
      padding: 10px 12px;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: var(--bg);
      color: var(--text);
      font-size: 0.92rem;
    }

    textarea {
      min-height: 85px;
      resize: vertical;
    }

    .row > input,
    .row > select {
      flex: 1 1 140px;
      width: auto;
    }

    button {
      cursor: pointer;
      border: none;
      border-radius: 10px;
      padding: 10px 14px;
      font-weight: 600;
      font-size: 0.9rem;
      transition: opacity 0.15s ease;
    }

    button:hover {
      opacity: 0.92;
    }

    .btn-primary {
      background: var(--primary);
      color: #ffffff;
    }

    .btn-soft {
      background: var(--primary-soft);
      color: var(--text);
      border: 1px solid var(--border);
    }

    .btn-outline {
      background: var(--surface);
      color: var(--text);
      border: 1px solid var(--border);
    }

    .btn-danger {
      background: transparent;
      color: var(--danger);
      padding: 6px 8px;
    }

    .tabs {
      display: flex;
      gap: 8px;
      overflow-x: auto;
      padding-bottom: 4px;
    }

    .tab-btn {
      white-space: nowrap;
      background: var(--surface);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 999px;
      padding: 8px 14px;
    }

    .tab-btn.active {
      background: var(--primary);
      color: #ffffff;
      border-color: var(--primary);
    }

    .panel {
      display: none;
    }

    .panel.active {
      display: grid;
      gap: 12px;
    }

    .stat-box {
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 12px;
    }

    .stat-val {
      font-size: 1.35rem;
      font-weight: 800;
      color: var(--primary);
      margin-top: 2px;
    }

    .progress-wrap {
      height: 8px;
      background: var(--surface-alt);
      border-radius: 999px;
      overflow: hidden;
      margin-top: 8px;
    }

    .progress-fill {
      height: 100%;
      background: var(--primary);
      width: 0%;
      transition: width 0.25s ease;
    }

    ul.clean {
      list-style: none;
      padding: 0;
      margin: 0;
      display: grid;
      gap: 8px;
    }

    .item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      padding: 10px 12px;
      border-radius: 12px;
      background: var(--bg);
      border: 1px solid var(--border);
      flex-wrap: wrap;
    }

    .done-text {
      text-decoration: line-through;
      opacity: 0.6;
    }

    .badge {
      display: inline-block;
      padding: 3px 9px;
      border-radius: 999px;
      font-size: 0.78rem;
      background: var(--primary-soft);
      color: var(--text);
      border: 1px solid var(--border);
    }

    .badge-accum {
      background: #fef3c7;
      color: #92400e;
      border-color: #fcd34d;
    }

    .clock-big {
      text-align: center;
      font-size: 2.6rem;
      font-weight: 800;
      color: var(--primary);
      margin: 12px 0;
      letter-spacing: 2px;
    }

    .quote-box {
      background: var(--surface-alt);
      border-right: 4px solid var(--primary);
      padding: 10px 14px;
      border-radius: 10px;
      font-size: 0.92rem;
    }

    .notice {
      font-size: 0.86rem;
      color: var(--primary-dark);
      font-weight: 600;
      min-height: 20px;
    }

    .hidden {
      display: none;
    }
  </style>
</head>
<body>
  <div class="app">
    <div class="card">
      <div class="header-top">
        <div>
          <h1 id="appTitle">مخطط التوجيهي الذكي - الأردن</h1>
          <p class="muted" id="greetingLine">أهلاً بكِ في مساحة التخطيط والمتابعة للدراسة والامتحانات.</p>
        </div>
        <div class="row">
          <button type="button" class="btn-outline" id="cycleThemeBtn">تبديل الثيم</button>
          <button type="button" class="btn-soft" id="toggleGuideBtn">دليل سريع</button>
        </div>
      </div>

      <div id="guideBox" class="quote-box hidden" style="margin-top: 12px;">
        <strong>دليل استخدام سريع:</strong> اختاري التبويب المناسب من الأسفل (المهام والتراكمات، الوقت وPomodoro، الامتحانات والسنوات، متابعة الأهل، الخطط والباقات، الإعدادات والنسخ). يتم حفظ كل تعديلاتكِ تلقائياً على متصفحكِ.
      </div>

      <div class="grid-3" style="margin-top: 14px;">
        <div class="stat-box">
          <div class="muted">نسبة إنجاز المهام</div>
          <div class="stat-val" id="overallPct">0%</div>
          <div class="progress-wrap"><div class="progress-fill" id="overallBar"></div></div>
        </div>
        <div class="stat-box">
          <div class="muted">الدروس المتراكمة</div>
          <div class="stat-val" id="accumCount">0</div>
          <div class="muted" id="streakLabel">سلسلة الالتزام: 0 يوم</div>
        </div>
        <div class="stat-box">
          <div class="muted">جلسات Pomodoro المنجزة</div>
          <div class="stat-val" id="pomoCountVal">0</div>
          <div class="muted" id="examCountdownTop">عدّاد الامتحان غير محدد</div>
        </div>
      </div>

      <div class="quote-box" style="margin-top: 12px;" id="quoteBox">
        الخطوات الصغيرة المستمرة يومياً تبني نتيجة كبيرة ومريحة وقت الامتحان.
      </div>
    </div>

    <div class="tabs" role="tablist">
      <button type="button" class="tab-btn active" data-tab="tasks">المهام والتراكمات</button>
      <button type="button" class="tab-btn" data-tab="time">الوقت وPomodoro</button>
      <button type="button" class="tab-btn" data-tab="exams">الامتحانات والسنوات</button>
      <button type="button" class="tab-btn" data-tab="parents">متابعة الأهل</button>
      <button type="button" class="tab-btn" data-tab="plans">الخطط والباقات</button>
      <button type="button" class="tab-btn" data-tab="settings">الإعدادات والنسخ</button>
    </div>

    <!-- 1. المهام والتراكمات والمواد -->
    <section class="panel active" id="panel-tasks">
      <div class="card">
        <h2>هدف اليوم / تحدي اليوم</h2>
        <div class="row">
          <input id="dailyGoalInput" type="text" placeholder="ما هو الهدف الأساسي الذي يجب إنجازه اليوم مهما صار؟" />
          <button type="button" class="btn-primary" id="saveDailyGoalBtn">حفظ الهدف</button>
        </div>
        <div class="muted" id="dailyGoalDisplay" style="margin-top: 8px;">لم يتم تحديد هدف اليوم بعد.</div>
      </div>

      <div class="card">
        <h2>إضافة مهمة أو درس</h2>
        <div class="row">
          <select id="taskSubject">
            <option value="عربي تخصص">عربي تخصص</option>
            <option value="إنجليزي">إنجليزي</option>
            <option value="رياضيات">رياضيات</option>
            <option value="تاريخ الأردن">تاريخ الأردن</option>
            <option value="تربية إسلامية">تربية إسلامية</option>
            <option value="مادة اختيارية">مادة اختيارية</option>
          </select>
          <input id="taskTitle" type="text" placeholder="اكتبي اسم الدرس أو المهمة..." />
          <select id="taskPeriod">
            <option value="صباحية">فترة صباحية</option>
            <option value="بعد الظهر">بعد الظهر</option>
            <option value="مسائية">فترة مسائية</option>
            <option value="مراجعة ليلية">مراجعة ليلية</option>
          </select>
          <select id="taskDifficulty">
            <option value="متوسط">متوسط</option>
            <option value="سهل">سهل</option>
            <option value="صعب">صعب</option>
            <option value="يحتاج مراجعة مكثفة">يحتاج مراجعة مكثفة</option>
          </select>
          <button type="button" class="btn-primary" id="addTaskBtn">إضافة</button>
        </div>

        <div class="row" style="margin-top: 10px;">
          <input id="taskSearch" type="text" placeholder="بحث سريع في المهام..." />
          <select id="filterSubject">
            <option value="ALL">كل المواد</option>
            <option value="عربي تخصص">عربي تخصص</option>
            <option value="إنجليزي">إنجليزي</option>
            <option value="رياضيات">رياضيات</option>
            <option value="تاريخ الأردن">تاريخ الأردن</option>
            <option value="تربية إسلامية">تربية إسلامية</option>
            <option value="مادة اختيارية">مادة اختيارية</option>
          </select>
          <select id="filterStatus">
            <option value="ALL">كل الحالات</option>
            <option value="OPEN">غير منجز</option>
            <option value="DONE">منجز</option>
            <option value="ACCUM">متراكم فقط</option>
          </select>
          <button type="button" class="btn-soft" id="autoScheduleAccumBtn">جدولة التراكمات تلقائياً</button>
        </div>
        <div class="notice" id="taskNotice" style="margin-top: 6px;"></div>

        <ul class="clean" id="tasksList" style="margin-top: 10px;"></ul>
      </div>

      <div class="card">
        <h2>نسب الإنجاز وجاهزية المواد</h2>
        <div class="grid-2" id="subjectsProgressGrid"></div>
      </div>

      <div class="card">
        <h2>قائمة مراجعة سريعة (حفظيات / قواعد / قوانين / خرائط)</h2>
        <div class="row">
          <input id="checkInput" type="text" placeholder="أضيفي نقطة مراجعة سريعة أو قاعدة..." />
          <button type="button" class="btn-soft" id="addCheckBtn">إضافة للقائمة</button>
        </div>
        <ul class="clean" id="checklistEl" style="margin-top: 10px;"></ul>
      </div>
    </section>

    <!-- 2. الوقت والتركيز وPomodoro -->
    <section class="panel" id="panel-time">
      <div class="card">
        <h2>مؤقت Pomodoro وساعة الدراسة</h2>
        <div class="row" style="justify-content: space-between;">
          <div class="row">
            <button type="button" class="tab-btn active" id="modeFocusBtn">تركيز</button>
            <button type="button" class="tab-btn" id="modeBreakBtn">استراحة</button>
          </div>
          <div class="row">
            <label class="muted" for="focusMinInput">تركيز (د):</label>
            <input id="focusMinInput" type="number" min="1" max="120" value="25" style="width: 78px;" />
            <label class="muted" for="breakMinInput">استراحة (د):</label>
            <input id="breakMinInput" type="number" min="1" max="60" value="5" style="width: 78px;" />
          </div>
        </div>
        <div class="clock-big" id="pomoClock">25:00</div>
        <div class="row" style="justify-content: center;">
          <button type="button" class="btn-primary" id="pomoStartBtn">ابدأ</button>
          <button type="button" class="btn-soft" id="pomoResetBtn">إعادة ضبط</button>
        </div>
      </div>

      <div class="card">
        <h2>حاسبة الوقت المتاح وساعات الدراسة المطلوبة</h2>
        <div class="grid-2">
          <div>
            <label class="muted" for="freeHoursInput">ساعات الفراغ المتاحة اليوم</label>
            <input id="freeHoursInput" type="number" step="0.5" min="0" max="24" value="4" />
          </div>
          <div>
            <label class="muted" for="minsPerTaskInput">متوسط الوقت لكل مهمة (بالدقائق)</label>
            <input id="minsPerTaskInput" type="number" min="10" max="240" value="45" />
          </div>
        </div>
        <div class="quote-box" id="timeCalcResult" style="margin-top: 12px;"></div>
      </div>
    </section>

    <!-- 3. الامتحانات والسنوات السابقة والأخطاء -->
    <section class="panel" id="panel-exams">
      <div class="card">
        <h2>عدّاد الامتحانات وخطة المراجعة</h2>
        <div class="grid-2">
          <div>
            <label class="muted" for="examNameInput">اسم الامتحان أو الموعد القادم</label>
            <input id="examNameInput" type="text" placeholder="مثال: امتحان الرياضيات / المراجعة النهائية" />
          </div>
          <div>
            <label class="muted" for="examDateInput">تاريخ الامتحان</label>
            <input id="examDateInput" type="date" />
          </div>
        </div>
        <div class="row" style="margin-top: 10px;">
          <button type="button" class="btn-primary" id="saveExamBtn">حفظ موعد الامتحان</button>
        </div>
        <div class="stat-box" id="examPlanBox" style="margin-top: 12px;"></div>
      </div>

      <div class="card">
        <h2>متتبع السنوات السابقة والأسئلة الوزارية</h2>
        <div class="row">
          <select id="pastSubject">
            <option value="عربي تخصص">عربي تخصص</option>
            <option value="إنجليزي">إنجليزي</option>
            <option value="رياضيات">رياضيات</option>
            <option value="تاريخ الأردن">تاريخ الأردن</option>
            <option value="تربية إسلامية">تربية إسلامية</option>
            <option value="مادة اختيارية">مادة اختيارية</option>
          </select>
          <input id="pastYear" type="text" placeholder="السنة أو الدورة (مثال: 2024 تكميلي)" />
          <select id="pastStatus">
            <option value="لم يُحل">لم يُحل</option>
            <option value="قيد الحل">قيد الحل</option>
            <option value="محلول ومراجع">محلول ومراجع</option>
          </select>
          <button type="button" class="btn-primary" id="addPastBtn">إضافة</button>
        </div>
        <ul class="clean" id="pastList" style="margin-top: 10px;"></ul>
      </div>

      <div class="card">
        <h2>سجل الأخطاء المتكررة</h2>
        <div class="row">
          <select id="errType">
            <option value="تسرع">تسرع</option>
            <option value="خطأ إشارة/حساب">خطأ إشارة/حساب</option>
            <option value="نسيان قاعدة">نسيان قاعدة</option>
            <option value="فهم خاطئ للسؤال">فهم خاطئ للسؤال</option>
          </select>
          <input id="errNote" type="text" placeholder="اكتبي ملاحظة مختصرة لتجنب تكرار الخطأ..." />
          <button type="button" class="btn-soft" id="addErrBtn">تسجيل الخطأ</button>
        </div>
        <ul class="clean" id="errList" style="margin-top: 10px;"></ul>
      </div>
    </section>

    <!-- 4. لوحة متابعة للأهل -->
    <section class="panel" id="panel-parents">
      <div class="card">
        <h2>ملخص وتطمين سريع للأهل</h2>
        <p class="muted">عرض مبسّط يوضح التزام الطالب، إنجاز المهام، والتراكمات بدون تفاصيل معقدة.</p>
        <div id="parentSummaryBox" class="stat-box" style="margin-top: 10px;"></div>
        <div class="row" style="margin-top: 12px;">
          <button type="button" class="btn-primary" id="copyParentReportBtn">نسخ ملخص التقرير للأهل</button>
          <span class="notice" id="copyStatusMsg"></span>
        </div>
      </div>

      <div class="card">
        <h2>قالب متابعة ومكافآت الالتزام المنزلي</h2>
        <div class="row">
          <input id="rewardInput" type="text" placeholder="مثال: إنجاز خطة الأسبوع يمنح مكافأة أو استراحة مميزة..." />
          <button type="button" class="btn-soft" id="saveRewardBtn">حفظ المكافأة</button>
        </div>
        <div class="quote-box" id="rewardDisplay" style="margin-top: 10px;">لم تُحدد مكافأة أسبوعية بعد.</div>
      </div>
    </section>

    <!-- 5. الخطط الجاهزة والباقات -->
    <section class="panel" id="panel-plans">
      <div class="card">
        <h2>جداول جاهزة قابلة للتطبيق بنقرة واحدة</h2>
        <div class="grid-2">
          <div class="stat-box">
            <h3>خطة تنظيم التراكمات</h3>
            <p class="muted">تضيف مهام مراجعة وتراكمات سريعة للمواد الأساسية لتبدأي فوراً.</p>
            <button type="button" class="btn-primary" id="applyAccumPlanBtn" style="margin-top: 10px;">تطبيق الخطة</button>
          </div>
          <div class="stat-box">
            <h3>خطة أسبوعية متوازنة</h3>
            <p class="muted">توزع مهام يومية متوازنة بين المواد والسنوات السابقة.</p>
            <button type="button" class="btn-soft" id="applyBalancedPlanBtn" style="margin-top: 10px;">تطبيق الخطة</button>
          </div>
        </div>
        <div class="notice" id="planNotice" style="margin-top: 10px;"></div>
      </div>

      <div class="card">
        <h2>النسخة الأساسية مقابل الباقات الإضافية</h2>
        <div class="grid-2">
          <div class="stat-box">
            <h3>النسخة الأساسية</h3>
            <p class="muted">إدارة المهام، مؤقت Pomodoro، نسب الإنجاز، متابعة التراكمات، وملخص الأهل.</p>
          </div>
          <div class="stat-box">
            <h3>الباقة الموسّعة / المزايا الإضافية</h3>
            <p class="muted">خطط مراجعة مخصصة حسب الفرع والجدول، قوالب متابعة أسبوعية للأهل، وتنظيم مكثف للسنوات السابقة.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- 6. الإعدادات والنسخ الاحتياطي -->
    <section class="panel" id="panel-settings">
      <div class="card">
        <h2>تخصيص الحساب والهدف</h2>
        <div class="grid-2">
          <div>
            <label class="muted" for="profileName">اسم الطالب / الطالبة</label>
            <input id="profileName" type="text" placeholder="مثال: تيمه" />
          </div>
          <div>
            <label class="muted" for="profileTrack">الفرع أو المسار</label>
            <input id="profileTrack" type="text" placeholder="مثال: توجيهي الأردن" />
          </div>
          <div>
            <label class="muted" for="profileTarget">الهدف أو المعدل الطموح</label>
            <input id="profileTarget" type="text" placeholder="مثال: معدل عالٍ وراحة نفسية" />
          </div>
          <div>
            <label class="muted" for="profileTheme">الثيم</label>
            <select id="profileTheme">
              <option value="girls">ثيم البنات (وردي)</option>
              <option value="boys">ثيم الشباب (أزرق)</option>
              <option value="night">الوضع الليلي</option>
            </select>
          </div>
        </div>
        <div class="row" style="margin-top: 12px;">
          <button type="button" class="btn-primary" id="saveProfileBtn">حفظ الإعدادات</button>
          <span class="notice" id="profileNotice"></span>
        </div>
      </div>

      <div class="card">
        <h2>النسخ الاحتياطي وإعادة الضبط</h2>
        <div class="row" style="margin-bottom: 10px;">
          <button type="button" class="btn-soft" id="exportDataBtn">تصدير نسخة احتياطية (JSON)</button>
          <button type="button" class="btn-outline" id="resetWeeklyBtn">إعادة ضبط المهام المنجزة</button>
        </div>
        <textarea id="backupArea" placeholder="تظهر هنا النسخة الاحتياطية عند التصدير، أو الصقي نسخة محفوظة هنا للاستعادة..."></textarea>
        <div class="row" style="margin-top: 8px;">
          <button type="button" class="btn-primary" id="importDataBtn">استعادة البيانات من النص</button>
          <span class="notice" id="backupNotice"></span>
        </div>
      </div>
    </section>
  </div>

  <script>
    (function () {
      const STORAGE_KEY = "tawjihi_smart_planner_v3";
      const SUBJECTS = [
        "عربي تخصص",
        "إنجليزي",
        "رياضيات",
        "تاريخ الأردن",
        "تربية إسلامية",
        "مادة اختيارية"
      ];
      const QUOTES = [
        "الخطوات الصغيرة المستمرة يومياً تبني نتيجة كبيرة ومريحة وقت الامتحان.",
        "إنهاء درس متراكم اليوم يخفف ضغطاً كبيراً عنكِ في الأسابيع القادمة.",
        "التركيز في جلسة قصيرة واضحة أفضل من ساعات طويلة مشتتة."
      ];

      function getTodayKey() {
        const now = new Date();
        const y = now.getFullYear();
        const m = String(now.getMonth() + 1).padStart(2, "0");
        const d = String(now.getDate()).padStart(2, "0");
        return `${y}-${m}-${d}`;
      }

      function getYesterdayKey() {
        const yDate = new Date();
        yDate.setDate(yDate.getDate() - 1);
        const y = yDate.getFullYear();
        const m = String(yDate.getMonth() + 1).padStart(2, "0");
        const d = String(yDate.getDate()).padStart(2, "0");
        return `${y}-${m}-${d}`;
      }

      const defaultState = {
        theme: "girls",
        name: "",
        track: "توجيهي الأردن",
        target: "",
        dailyGoal: "",
        reward: "",
        streak: 1,
        lastActiveDate: getTodayKey(),
        pomoDone: 0,
        focusMin: 25,
        breakMin: 5,
        freeHours: 4,
        minsPerTask: 45,
        examName: "",
        examDate: "",
        tasks: [],
        checklist: [],
        pastPapers: [],
        errors: []
      };

      function loadState() {
        try {
          const raw = localStorage.getItem(STORAGE_KEY);
          if (!raw) return { ...defaultState };
          const parsed = JSON.parse(raw);
          const merged = {
            ...defaultState,
            ...(parsed && typeof parsed === "object" ? parsed : {}),
            tasks: Array.isArray(parsed && parsed.tasks) ? parsed.tasks : [],
            checklist: Array.isArray(parsed && parsed.checklist) ? parsed.checklist : [],
            pastPapers: Array.isArray(parsed && parsed.pastPapers) ? parsed.pastPapers : [],
            errors: Array.isArray(parsed && parsed.errors) ? parsed.errors : []
          };

          const today = getTodayKey();
          const yesterday = getYesterdayKey();
          if (merged.lastActiveDate !== today) {
            if (merged.lastActiveDate === yesterday) {
              merged.streak = (Number(merged.streak) || 0) + 1;
            } else {
              merged.streak = 1;
            }
            merged.lastActiveDate = today;
          }
          return merged;
        } catch (e) {
          return { ...defaultState };
        }
      }

      let state = loadState();

      function saveState() {
        try {
          localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
        } catch (e) {
          // تجاهل أخطاء التخزين إذا كان وضع التصفح الخاص مقيّداً
        }
        renderAll();
      }

      function setNotice(id, msg) {
        const el = document.getElementById(id);
        if (!el) return;
        el.textContent = msg;
        if (msg) {
          clearTimeout(el._timer);
          el._timer = setTimeout(() => {
            el.textContent = "";
          }, 3500);
        }
      }

      // Tabs
      document.querySelectorAll(".tab-btn[data-tab]").forEach((btn) => {
        btn.addEventListener("click", () => {
          document.querySelectorAll(".tab-btn[data-tab]").forEach((b) => b.classList.remove("active"));
          document.querySelectorAll(".panel").forEach((p) => p.classList.remove("active"));
          btn.classList.add("active");
          const targetPanel = document.getElementById("panel-" + btn.dataset.tab);
          if (targetPanel) targetPanel.classList.add("active");
        });
      });

      // Theme & Guide
      const themeOrder = ["girls", "boys", "night"];
      document.getElementById("cycleThemeBtn").addEventListener("click", () => {
        const idx = themeOrder.indexOf(state.theme);
        state.theme = themeOrder[(idx + 1) % themeOrder.length];
        saveState();
      });

      document.getElementById("toggleGuideBtn").addEventListener("click", () => {
        document.getElementById("guideBox").classList.toggle("hidden");
      });

      // Daily goal, Reward & Profile
      document.getElementById("saveDailyGoalBtn").addEventListener("click", () => {
        state.dailyGoal = document.getElementById("dailyGoalInput").value.trim();
        saveState();
        setNotice("taskNotice", "تم حفظ هدف اليوم.");
      });

      document.getElementById("saveRewardBtn").addEventListener("click", () => {
        state.reward = document.getElementById("rewardInput").value.trim();
        saveState();
        setNotice("copyStatusMsg", "تم حفظ مكافأة الالتزام.");
      });

      document.getElementById("saveProfileBtn").addEventListener("click", () => {
        state.name = document.getElementById("profileName").value.trim();
        state.track = document.getElementById("profileTrack").value.trim() || "توجيهي الأردن";
        state.target = document.getElementById("profileTarget").value.trim();
        state.theme = document.getElementById("profileTheme").value;
        saveState();
        setNotice("profileNotice", "تم حفظ الإعدادات بنجاح.");
      });

      // Tasks
      document.getElementById("addTaskBtn").addEventListener("click", () => {
        const titleInput = document.getElementById("taskTitle");
        const title = titleInput.value.trim();
        if (!title) {
          setNotice("taskNotice", "اكتبي اسم الدرس أو المهمة أولاً.");
          return;
        }
        state.tasks.unshift({
          id: Date.now() + "-" + Math.random().toString(36).slice(2, 7),
          subject: document.getElementById("taskSubject").value,
          title,
          period: document.getElementById("taskPeriod").value,
          difficulty: document.getElementById("taskDifficulty").value,
          done: false,
          accum: false
        });
        titleInput.value = "";
        saveState();
        setNotice("taskNotice", "تمت إضافة المهمة.");
      });

      document.getElementById("autoScheduleAccumBtn").addEventListener("click", () => {
        const periods = ["صباحية", "بعد الظهر", "مسائية", "مراجعة ليلية"];
        let idx = 0;
        state.tasks.forEach((t) => {
          if (!t.done && t.accum) {
            t.period = periods[idx % periods.length];
            idx++;
          }
        });
        saveState();
        setNotice("taskNotice", idx ? `تمت جدولة ${idx} مهمة متراكمة على الفترات.` : "لا توجد مهام متراكمة غير منجزة لجدولتها.");
      });

      ["taskSearch", "filterSubject", "filterStatus"].forEach((id) => {
        const el = document.getElementById(id);
        el.addEventListener("input", renderTasks);
        el.addEventListener("change", renderTasks);
      });

      function renderTasks() {
        const q = document.getElementById("taskSearch").value.trim().toLowerCase();
        const subF = document.getElementById("filterSubject").value;
        const stF = document.getElementById("filterStatus").value;
        const list = document.getElementById("tasksList");
        list.innerHTML = "";

        const filtered = state.tasks.filter((t) => {
          if (subF !== "ALL" && t.subject !== subF) return false;
          if (stF === "OPEN" && t.done) return false;
          if (stF === "DONE" && !t.done) return false;
          if (stF === "ACCUM" && !t.accum) return false;
          if (q && !t.title.toLowerCase().includes(q) && !t.subject.toLowerCase().includes(q)) return false;
          return true;
        });

        if (!filtered.length) {
          list.innerHTML = '<div class="muted">لا توجد مهام مطابقة للعرض حالياً.</div>';
          return;
        }

        filtered.forEach((t) => {
          const li = document.createElement("li");
          li.className = "item";

          const left = document.createElement("div");
          left.style.flex = "1";

          const span = document.createElement("div");
          span.textContent = t.title;
          span.style.fontWeight = "600";
          span.style.cursor = "pointer";
          if (t.done) span.classList.add("done-text");
          span.addEventListener("click", () => {
            t.done = !t.done;
            if (t.done) t.accum = false;
            saveState();
          });

          const meta = document.createElement("div");
          meta.className = "row";
          meta.style.marginTop = "4px";

          [t.subject, t.period, t.difficulty].forEach((tagText) => {
            const b = document.createElement("span");
            b.className = "badge";
            b.textContent = tagText;
            meta.appendChild(b);
          });

          if (t.accum) {
            const accBadge = document.createElement("span");
            accBadge.className = "badge badge-accum";
            accBadge.textContent = "متراكم";
            meta.appendChild(accBadge);
          }

          left.append(span, meta);

          const actions = document.createElement("div");
          actions.className = "row";

          const accumBtn = document.createElement("button");
          accumBtn.type = "button";
          accumBtn.className = "btn-soft";
          accumBtn.textContent = t.accum ? "إلغاء التراكم" : "متراكم";
          accumBtn.addEventListener("click", () => {
            t.accum = !t.accum;
            saveState();
          });

          const delBtn = document.createElement("button");
          delBtn.type = "button";
          delBtn.className = "btn-danger";
          delBtn.textContent = "حذف";
          delBtn.addEventListener("click", () => {
            state.tasks = state.tasks.filter((x) => x.id !== t.id);
            saveState();
          });

          actions.append(accumBtn, delBtn);
          li.append(left, actions);
          list.appendChild(li);
        });
      }

      function renderSubjectsProgress() {
        const grid = document.getElementById("subjectsProgressGrid");
        grid.innerHTML = "";
        SUBJECTS.forEach((sub) => {
          const subTasks = state.tasks.filter((t) => t.subject === sub);
          const doneCount = subTasks.filter((t) => t.done).length;
          const pct = subTasks.length ? Math.round((doneCount / subTasks.length) * 100) : 0;
          const accumSub = subTasks.filter((t) => !t.done && t.accum).length;

          const div = document.createElement("div");
          div.className = "stat-box";

          const top = document.createElement("div");
          top.style.display = "flex";
          top.style.justifyContent = "space-between";
          top.style.alignItems = "center";

          const strong = document.createElement("strong");
          strong.textContent = sub;

          const pctBadge = document.createElement("span");
          pctBadge.className = "badge";
          pctBadge.textContent = `${pct}%`;

          top.append(strong, pctBadge);

          const wrap = document.createElement("div");
          wrap.className = "progress-wrap";
          const fill = document.createElement("div");
          fill.className = "progress-fill";
          fill.style.width = `${pct}%`;
          wrap.appendChild(fill);

          const info = document.createElement("div");
          info.className = "muted";
          info.style.marginTop = "6px";
          info.textContent = `منجز: ${doneCount}/${subTasks.length}${accumSub ? ` • متراكم: ${accumSub}` : ""}`;

          div.append(top, wrap, info);
          grid.appendChild(div);
        });
      }

      // Checklist
      document.getElementById("addCheckBtn").addEventListener("click", () => {
        const input = document.getElementById("checkInput");
        const val = input.value.trim();
        if (!val) return;
        state.checklist.unshift({
          id: Date.now() + "-" + Math.random().toString(36).slice(2, 7),
          text: val,
          done: false
        });
        input.value = "";
        saveState();
      });

      function renderChecklist() {
        const ul = document.getElementById("checklistEl");
        ul.innerHTML = "";
        state.checklist.forEach((c) => {
          const li = document.createElement("li");
          li.className = "item";

          const sp = document.createElement("span");
          sp.textContent = c.text;
          sp.style.cursor = "pointer";
          if (c.done) sp.classList.add("done-text");
          sp.addEventListener("click", () => {
            c.done = !c.done;
            saveState();
          });

          const del = document.createElement("button");
          del.type = "button";
          del.className = "btn-danger";
          del.textContent = "حذف";
          del.addEventListener("click", () => {
            state.checklist = state.checklist.filter((x) => x.id !== c.id);
            saveState();
          });

          li.append(sp, del);
          ul.appendChild(li);
        });
      }

      // Pomodoro & Time calculator
      let pomoMode = "focus";
      let pomoSec = (Number(state.focusMin) || 25) * 60;
      let pomoInterval = null;

      function syncPomoSeconds() {
        const mins = pomoMode === "focus" ? (Number(state.focusMin) || 25) : (Number(state.breakMin) || 5);
        pomoSec = mins * 60;
        renderClock();
      }

      function renderClock() {
        const safeSec = Math.max(0, pomoSec);
        const m = String(Math.floor(safeSec / 60)).padStart(2, "0");
        const s = String(safeSec % 60).padStart(2, "0");
        document.getElementById("pomoClock").textContent = `${m}:${s}`;
      }

      document.getElementById("modeFocusBtn").addEventListener("click", () => {
        clearInterval(pomoInterval);
        pomoInterval = null;
        document.getElementById("pomoStartBtn").textContent = "ابدأ";
        pomoMode = "focus";
        document.getElementById("modeFocusBtn").classList.add("active");
        document.getElementById("modeBreakBtn").classList.remove("active");
        syncPomoSeconds();
      });

      document.getElementById("modeBreakBtn").addEventListener("click", () => {
        clearInterval(pomoInterval);
        pomoInterval = null;
        document.getElementById("pomoStartBtn").textContent = "ابدأ";
        pomoMode = "break";
        document.getElementById("modeBreakBtn").classList.add("active");
        document.getElementById("modeFocusBtn").classList.remove("active");
        syncPomoSeconds();
      });

      document.getElementById("focusMinInput").addEventListener("change", (e) => {
        state.focusMin = Math.min(120, Math.max(1, Number(e.target.value) || 25));
        if (pomoMode === "focus" && !pomoInterval) syncPomoSeconds();
        saveState();
      });

      document.getElementById("breakMinInput").addEventListener("change", (e) => {
        state.breakMin = Math.min(60, Math.max(1, Number(e.target.value) || 5));
        if (pomoMode === "break" && !pomoInterval) syncPomoSeconds();
        saveState();
      });

      document.getElementById("pomoStartBtn").addEventListener("click", () => {
        if (pomoInterval) {
          clearInterval(pomoInterval);
          pomoInterval = null;
          document.getElementById("pomoStartBtn").textContent = "استئناف";
          return;
        }
        document.getElementById("pomoStartBtn").textContent = "إيقاف";
        pomoInterval = setInterval(() => {
          pomoSec -= 1;
          renderClock();
          if (pomoSec <= 0) {
            clearInterval(pomoInterval);
            pomoInterval = null;
            document.getElementById("pomoStartBtn").textContent = "ابدأ";
            if (pomoMode === "focus") {
              state.pomoDone = (Number(state.pomoDone) || 0) + 1;
            }
            pomoMode = pomoMode === "focus" ? "break" : "focus";
            document.getElementById("modeFocusBtn").classList.toggle("active", pomoMode === "focus");
            document.getElementById("modeBreakBtn").classList.toggle("active", pomoMode === "break");
            syncPomoSeconds();
            saveState();
          }
        }, 1000);
      });

      document.getElementById("pomoResetBtn").addEventListener("click", () => {
        clearInterval(pomoInterval);
        pomoInterval = null;
        document.getElementById("pomoStartBtn").textContent = "ابدأ";
        syncPomoSeconds();
      });

      ["freeHoursInput", "minsPerTaskInput"].forEach((id) => {
        document.getElementById(id).addEventListener("input", () => {
          state.freeHours = Math.min(24, Math.max(0, Number(document.getElementById("freeHoursInput").value) || 0));
          state.minsPerTask = Math.min(240, Math.max(10, Number(document.getElementById("minsPerTaskInput").value) || 45));
          saveState();
        });
      });

      function renderTimeCalc() {
        const availMins = Math.round((Number(state.freeHours) || 0) * 60);
        const openTasks = state.tasks.filter((t) => !t.done).length;
        const neededMins = openTasks * (Number(state.minsPerTask) || 45);
        const neededHrs = (neededMins / 60).toFixed(1);
        const statusMsg = neededMins > availMins
          ? "الخطة الحالية أكبر من وقت الفراغ المتاح اليوم؛ يُنصح بتأجيل مهمة غير عاجلة أو تقسيمها."
          : "الوقت المتاح اليوم مناسب ومريح للمهام غير المنجزة.";

        document.getElementById("timeCalcResult").innerHTML = `
          <strong>الوقت المتاح اليوم:</strong> ${state.freeHours} ساعة (${availMins} دقيقة) •
          <strong>التقدير للمهام المتبقية (${openTasks}):</strong> ${neededHrs} ساعة<br/>
          <span class="muted">${statusMsg}</span>
        `;
      }

      // Exams, Past papers & Errors
      document.getElementById("saveExamBtn").addEventListener("click", () => {
        state.examName = document.getElementById("examNameInput").value.trim();
        state.examDate = document.getElementById("examDateInput").value;
        saveState();
      });

      function getDaysLeft() {
        if (!state.examDate) return null;
        const parts = state.examDate.split("-");
        if (parts.length !== 3) return null;
        const target = new Date(Number(parts[0]), Number(parts[1]) - 1, Number(parts[2]));
        const now = new Date();
        now.setHours(0, 0, 0, 0);
        const diff = Math.round((target - now) / (1000 * 60 * 60 * 24));
        return Number.isNaN(diff) ? null : diff;
      }

      function renderExamBox() {
        const days = getDaysLeft();
        const topLabel = document.getElementById("examCountdownTop");
        const box = document.getElementById("examPlanBox");

        if (days === null) {
          topLabel.textContent = "عدّاد الامتحان غير محدد";
          box.innerHTML = '<span class="muted">حدّدي اسم الامتحان وتاريخه لعرض العدّاد وتوزيع المراجعة.</span>';
          return;
        }
        const label = state.examName || "الامتحان القادم";
        topLabel.textContent = `${label}: ${days} يوم`;
        const openTasks = state.tasks.filter((t) => !t.done).length;
        const perDay = days > 0 ? Math.max(1, Math.ceil(openTasks / days)) : openTasks;
        box.innerHTML = `
          <strong>${label}</strong> — المتبقي: <strong>${days}</strong> يوم.<br/>
          <span class="muted">لتغطية ${openTasks} مهمة متبقية قبل الموعد، المعدل المقترح حوالي ${perDay} مهمة يومياً مع أيام مراجعة وحل أسئلة.</span>
        `;
      }

      document.getElementById("addPastBtn").addEventListener("click", () => {
        const yearInput = document.getElementById("pastYear");
        const year = yearInput.value.trim();
        if (!year) return;
        state.pastPapers.unshift({
          id: Date.now() + "-" + Math.random().toString(36).slice(2, 7),
          subject: document.getElementById("pastSubject").value,
          year,
          status: document.getElementById("pastStatus").value
        });
        yearInput.value = "";
        saveState();
      });

      function renderPastPapers() {
        const ul = document.getElementById("pastList");
        ul.innerHTML = "";
        state.pastPapers.forEach((p) => {
          const li = document.createElement("li");
          li.className = "item";

          const info = document.createElement("div");
          const strong = document.createElement("strong");
          strong.textContent = p.subject;
          const badge = document.createElement("span");
          badge.className = "badge";
          badge.style.marginRight = "6px";
          badge.textContent = p.status;
          info.append(strong, document.createTextNode(` — ${p.year} `), badge);

          const del = document.createElement("button");
          del.type = "button";
          del.className = "btn-danger";
          del.textContent = "حذف";
          del.addEventListener("click", () => {
            state.pastPapers = state.pastPapers.filter((x) => x.id !== p.id);
            saveState();
          });

          li.append(info, del);
          ul.appendChild(li);
        });
      }

      document.getElementById("addErrBtn").addEventListener("click", () => {
        const noteInput = document.getElementById("errNote");
        const note = noteInput.value.trim();
        if (!note) return;
        state.errors.unshift({
          id: Date.now() + "-" + Math.random().toString(36).slice(2, 7),
          type: document.getElementById("errType").value,
          note
        });
        noteInput.value = "";
        saveState();
      });

      function renderErrors() {
        const ul = document.getElementById("errList");
        ul.innerHTML = "";
        state.errors.forEach((e) => {
          const li = document.createElement("li");
          li.className = "item";

          const info = document.createElement("div");
          const badge = document.createElement("span");
          badge.className = "badge";
          badge.textContent = e.type;
          info.append(badge, document.createTextNode(` ${e.note}`));

          const del = document.createElement("button");
          del.type = "button";
          del.className = "btn-danger";
          del.textContent = "حذف";
          del.addEventListener("click", () => {
            state.errors = state.errors.filter((x) => x.id !== e.id);
            saveState();
          });

          li.append(info, del);
          ul.appendChild(li);
        });
      }

      // Parents summary
      function buildParentSummaryText() {
        const total = state.tasks.length;
        const done = state.tasks.filter((t) => t.done).length;
        const pct = total ? Math.round((done / total) * 100) : 0;
        const accum = state.tasks.filter((t) => !t.done && t.accum).length;
        const nameStr = state.name ? `الطالب/ة: ${state.name} | ` : "";
        return `${nameStr}نسبة الإنجاز: ${pct}% (${done}/${total}) | الدروس المتراكمة: ${accum} | جلسات Pomodoro: ${state.pomoDone}`;
      }

      function renderParentBox() {
        document.getElementById("parentSummaryBox").innerHTML = `
          <div><strong>الملخص اليومي للأهل:</strong></div>
          <div style="margin-top:6px;">${buildParentSummaryText()}</div>
        `;
      }

      document.getElementById("copyParentReportBtn").addEventListener("click", async () => {
        const txt = buildParentSummaryText();
        try {
          if (navigator.clipboard && navigator.clipboard.writeText) {
            await navigator.clipboard.writeText(txt);
            setNotice("copyStatusMsg", "تم نسخ الملخص.");
          } else {
            setNotice("copyStatusMsg", txt);
          }
        } catch (e) {
          setNotice("copyStatusMsg", txt);
        }
      });

      // Preset plans
      function applyPresetPlan(kind) {
        const stamp = Date.now() + "-" + Math.random().toString(36).slice(2, 6);
        if (kind === "accum") {
          state.tasks.unshift(
            {
              id: stamp + "-1",
              subject: "رياضيات",
              title: "مراجعة درس متراكم وحل أسئلة وزارية",
              period: "صباحية",
              difficulty: "يحتاج مراجعة مكثفة",
              done: false,
              accum: true
            },
            {
              id: stamp + "-2",
              subject: "عربي تخصص",
              title: "مراجعة قاعدة متراكمة وتطبيق أمثلة",
              period: "مسائية",
              difficulty: "صعب",
              done: false,
              accum: true
            }
          );
          saveState();
          setNotice("planNotice", "تم تطبيق خطة تنظيم التراكمات وإضافة مهامها.");
        } else {
          state.tasks.unshift(
            {
              id: stamp + "-3",
              subject: "إنجليزي",
              title: "مفردات وقواعد + قراءة فقرة",
              period: "صباحية",
              difficulty: "متوسط",
              done: false,
              accum: false
            },
            {
              id: stamp + "-4",
              subject: "تاريخ الأردن",
              title: "تلخيص درس وحفظ التواريخ الأساسية",
              period: "بعد الظهر",
              difficulty: "سهل",
              done: false,
              accum: false
            }
          );
          saveState();
          setNotice("planNotice", "تم تطبيق الخطة الأسبوعية المتوازنة وإضافة مهامها.");
        }
      }

      document.getElementById("applyAccumPlanBtn").addEventListener("click", () => applyPresetPlan("accum"));
      document.getElementById("applyBalancedPlanBtn").addEventListener("click", () => applyPresetPlan("balanced"));

      // Backup & Reset
      document.getElementById("exportDataBtn").addEventListener("click", () => {
        document.getElementById("backupArea").value = JSON.stringify(state, null, 2);
        setNotice("backupNotice", "تم تصدير النسخة الاحتياطية في المربع.");
      });

      document.getElementById("importDataBtn").addEventListener("click", () => {
        const rawText = document.getElementById("backupArea").value.trim();
        if (!rawText) {
          setNotice("backupNotice", "الصقي نص النسخة الاحتياطية أولاً.");
          return;
        }
        try {
          const parsed = JSON.parse(rawText);
          if (!parsed || typeof parsed !== "object") throw new Error("invalid");
          state = {
            ...defaultState,
            ...parsed,
            tasks: Array.isArray(parsed.tasks) ? parsed.tasks : [],
            checklist: Array.isArray(parsed.checklist) ? parsed.checklist : [],
            pastPapers: Array.isArray(parsed.pastPapers) ? parsed.pastPapers : [],
            errors: Array.isArray(parsed.errors) ? parsed.errors : []
          };
          saveState();
          setNotice("backupNotice", "تمت استعادة البيانات بنجاح.");
        } catch (e) {
          setNotice("backupNotice", "النص غير صالح للاستعادة.");
        }
      });

      document.getElementById("resetWeeklyBtn").addEventListener("click", () => {
        state.tasks.forEach((t) => {
          t.done = false;
        });
        saveState();
        setNotice("backupNotice", "تمت إعادة ضبط حالة الإنجاز للمهام.");
      });

      function renderAll() {
        document.body.setAttribute("data-theme", state.theme);
        document.getElementById("profileTheme").value = state.theme;
        document.getElementById("profileName").value = state.name;
        document.getElementById("profileTrack").value = state.track;
        document.getElementById("profileTarget").value = state.target;
        document.getElementById("dailyGoalInput").value = state.dailyGoal;
        document.getElementById("rewardInput").value = state.reward;
        document.getElementById("focusMinInput").value = state.focusMin;
        document.getElementById("breakMinInput").value = state.breakMin;
        document.getElementById("freeHoursInput").value = state.freeHours;
        document.getElementById("minsPerTaskInput").value = state.minsPerTask;
        document.getElementById("examNameInput").value = state.examName;
        document.getElementById("examDateInput").value = state.examDate;

        document.getElementById("greetingLine").textContent = state.name
          ? `أهلاً ${state.name} — ${state.track}${state.target ? " | الهدف: " + state.target : ""}`
          : `أهلاً بكِ — ${state.track}`;

        document.getElementById("dailyGoalDisplay").textContent = state.dailyGoal
          ? `هدف اليوم: ${state.dailyGoal}`
          : "لم يتم تحديد هدف اليوم بعد.";

        document.getElementById("rewardDisplay").textContent = state.reward
          ? `مكافأة الالتزام: ${state.reward}`
          : "لم تُحدد مكافأة أسبوعية بعد.";

        const total = state.tasks.length;
        const done = state.tasks.filter((t) => t.done).length;
        const pct = total ? Math.round((done / total) * 100) : 0;
        const accumCount = state.tasks.filter((t) => !t.done && t.accum).length;

        document.getElementById("overallPct").textContent = `${pct}%`;
        document.getElementById("overallBar").style.width = `${pct}%`;
        document.getElementById("accumCount").textContent = String(accumCount);
        document.getElementById("streakLabel").textContent = `سلسلة الالتزام: ${state.streak} يوم`;
        document.getElementById("pomoCountVal").textContent = String(state.pomoDone);
        document.getElementById("quoteBox").textContent = QUOTES[new Date().getDate() % QUOTES.length];

        renderTasks();
        renderSubjectsProgress();
        renderChecklist();
        renderTimeCalc();
        renderExamBox();
        renderPastPapers();
        renderErrors();
        renderParentBox();
        if (!pomoInterval) renderClock();
      }

      renderAll();
    })();
  </script>
</body>
</html>
