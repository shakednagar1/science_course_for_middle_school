# Science & Technology Catch-up Course (Grades 7–8)

**[▶ Open the live course](https://shakednagar1.github.io/science_course_for_middle_school/)** · Hebrew, mobile friendly, no install

A self-paced web course I built for a student entering 9th grade with only a 6th-grade science background. It follows the Israeli Ministry of Education 7th-grade curriculum.

**What it does**
- 7 levels and 38 lessons, each with a video, slides, an open question with a model answer, and auto-graded check questions
- Gated progression: the next lesson unlocks only at 100%, and a level test (randomly drawn from a bank of 200+ questions, mixed difficulty) needs 80 to unlock the next level
- Every attempt and the student's progress are saved in the browser, and a copy-paste "progress code" moves progress between devices
- Videos pause automatically when the student changes slides (YouTube IFrame API)

**Built with:** plain HTML, CSS and JavaScript, no framework and no backend, hosted on GitHub Pages.

---

# מדע וטכנולוגיה – השלמת פערים (כיתות ז׳–ח׳)

קורס דיגיטלי בעברית ללמידה עצמית, לתלמידה שנכנסת לכיתה ט׳ ויודעת מדעים רק עד כיתה ו׳. הקורס בנוי לפי תוכנית הלימודים של משרד החינוך לכיתה ז׳, וברמה של מבחני המפמ״ר.

## איך פותחים

- **כאתר (מומלץ, עובד גם בטלפון):** ב־GitHub: Settings ← Pages ← Source: "Deploy from a branch", ובוחרים את הענף הראשי ותיקייה `/ (root)`. אחרי דקה הקורס זמין בכתובת `https://shakednagar1.github.io/science_course_for_middle_school/`.
- **מקומית:** פותחים את `index.html` בדפדפן. (הסרטונים צריכים אינטרנט.)

## איך הקורס עובד

- **7 שלבים בסדר קבוע** + שבוע חזרה ומבחן סיום, בתכנון ל־8 שבועות.
- **כל שיעור:** סרטון הסבר ← שקופיות עם הסבר ואיורים ← שאלה פתוחה שכותבים בה תשובה במילים שלך (ואז אפשר לראות תשובה לדוגמה) ← 4–6 שאלות בדיקה. לוחצים "בדיקת התשובות" ורואים כמה נכון (למשל 4/6). השיעור הבא נפתח רק ב־100%, וכל הניסיונות נשמרים (למשל 1/6, 4/6, 6/6).
- **מבחן שלב:** נפתח אחרי כל השיעורים בשלב. 15 שאלות מהשלב – 5 קלות, 7 בינוניות ו־3 מאתגרות עם חישוב (בסגנון מבחני המפמ״ר) – ועוד 3 שאלות חזרה משלבים קודמים. ציון 80 ומעלה פותח את השלב הבא. בכל ניסיון מוגרלות שאלות אחרות.
- **התקדמות** נשמרת בדפדפן. כדי לעבור בין מחשב לטלפון מעתיקים את "קוד ההתקדמות" בתחתית מפת הקורס ומדביקים אותו במכשיר השני.

## מצב הכתיבה

| שלב | נושא | מצב |
|---|---|---|
| 1 | גופים, חומרים ותכונותיהם | ✅ 7 שיעורים + מאגר 33 שאלות |
| 2 | שינויים בחומר ומודל החלקיקים | ✅ 6 שיעורים + מאגר 29 שאלות |
| 3 | אנרגיה | ✅ 5 שיעורים + מאגר 28 שאלות |
| 4 | התא | ✅ 6 שיעורים + מאגר 30 שאלות |
| 5 | מערכת ההובלה | ✅ 6 שיעורים + מאגר 29 שאלות |
| 6 | מאזן מים, מאזן חום והגוף כמערכת אחת | ✅ 5 שיעורים + מאגר 25 שאלות |
| 7 | טכנולוגיה | ✅ 3 שיעורים + מאגר 18 שאלות |
| ★ | חזרה ומבחן סיום כיתה ז׳ | ✅ 28 שאלות: מכל שלב קלה, 2 בינוניות ומאתגרת אחת |

## הסרטונים

נבחרו מרשימות של אתר משרד החינוך (פורטל עובדי הוראה) או מערוצים חינוכיים מוכרים (FuseSchool, Crash Course Kids). כדאי לצפות בהם פעם אחת לפני שהתלמידה מגיעה אליהם. סרטון שלא מתאים מחליפים בקלות: בקובץ השיעור משנים את `data-yt` למזהה של סרטון אחר ב־YouTube.

| שיעור | סרטון | שפה | מקור |
|---|---|---|---|
| 1.1 חקר מדעי | Isolating Variables – Crash Course Kids (`BXFU86GNmrg`) | אנגלית | Crash Course Kids |
| 1.2 מסה | What's Matter? – Crash Course Kids (`ELchwUIlWa8`) | אנגלית | Crash Course Kids |
| 1.3 נפח | משקל ונפח (`aIjoSyA9FhI`) | עברית | מומלץ באתר משרד החינוך |
| 1.4 צפיפות | Density of Different States (`nVrsgESZh-Y`) + ניסוי עמודת נוזלים (`ZgDnGFvEOUg`) | אנגלית / עברית | FuseSchool / משרד החינוך |
| 1.5 תכונות חומרים | תכונות החומר (`TZqhAf0fjvY`) | עברית | מומלץ באתר משרד החינוך |
| 1.6 האוויר | אוויר (`D7lTeSUj1l8`) | עברית | מומלץ באתר משרד החינוך |
| 1.7 שינוי אקלים | Climate Change and the Enhanced Greenhouse Effect (`MLDSG7yR1sI`) | אנגלית | FuseSchool |
| 2.1 חימום וקירור | Pressure in Gases (`NzKAJWTmlwg`) | אנגלית | FuseSchool |
| 2.2 מעברי מצב צבירה | Changes of State (`xYU7RSoOZ0U`) | אנגלית | FuseSchool |
| 2.3 מודל החלקיקים | States of Matter – Solids, Liquids & Gases (`21CR01rlmv4`) | אנגלית | FuseSchool |
| 2.4 פעפוע ולחץ | Diffusion of Gases (`KRLNDTmBFZY`) | אנגלית | FuseSchool |
| 2.5 הסבר מעברים | Melting, boiling, freezing, condensation and evaporation (`-UhChnl2fv0`) | אנגלית | ערוץ לא מאומת – לבדוק |
| 2.6 שימור מסה | קרח נמס על מאזניים (`BbdXDSpjYKU`) | ללא דיבור | ערוץ לא מאומת – לבדוק |
| 3.1 סוגי אנרגיה | Energy Stores and Transfers (`VUworhvk5rw`) | אנגלית | ערוץ לא מאומת – לבדוק |
| 3.2 המרות אנרגיה | Energy Stores & Transfers in 2 Minutes (`n-ZBIH0CVzQ`) | אנגלית | ערוץ לא מאומת – לבדוק |
| 3.3 חום וטמפרטורה | What's the difference between Heat and Temperature? (`2wqtK3GNFdQ`) | אנגלית | כנראה FuseSchool – לבדוק |
| 3.4 מעבר חום | Heat Transfer: Conduction, Convection & Radiation (`XRSiz7f5XWw`) | אנגלית | ערוץ לא מאומת – לבדוק |
| 3.5 שימור אנרגיה | Conservation of Energy (`Um04eHOqGlM`) | אנגלית | FuseSchool |
| 4.1 מאפייני החיים | Characteristics of Life (`cQPVXrV0GNA`) | אנגלית | Amoeba Sisters |
| 4.2 רמות ארגון | Biological Levels (`EtWknf1gzKo`) | אנגלית | Amoeba Sisters |
| 4.3 מבנה התא | Introduction to Cells: The Grand Cell Tour (`8IlzKri08kk`) | אנגלית | Amoeba Sisters |
| 4.4 מבנה ותפקוד | Intro To Cells: Animals & Plants (`LdKcTtabr6Y`) | אנגלית | כנראה FuseSchool – לבדוק |
| 4.5 נשימה ופוטוסינתזה | Photosynthesis & Respiration (`3XIyweZg6Sw`) | אנגלית | ערוץ לא מאומת – לבדוק |
| 4.6 מיון יצורים | Animal Classification (`L6anmd7DnYw`) | אנגלית | ערוץ לא מאומת – לבדוק |
| 5.1 למה צריך הובלה | מבוא למערכת ההובלה – עמרי אירם (`Di3uXJprtkk`) | עברית | מומלץ באתר משרד החינוך |
| 5.2 הלב | How the heart actually pumps blood (`ruM4Xxhx32U`) | אנגלית | TED-Ed, מומלץ באתר משרד החינוך |
| 5.3 כלי דם ומחזורים | מתחת לעור: מחזור הדם (`QWJS8doFhY4`) | עברית | כאן חינוכית, מומלץ באתר משרד החינוך |
| 5.4 הדם | הדם ומרכיביו (`7FeG4caTASk`) | עברית | מומלץ באתר משרד החינוך |
| 5.5 בריאות הלב | What happens during a heart attack? (`3_PYnWVoUzM`) | אנגלית | TED-Ed |
| 5.6 עצה ושיפה | Xylem and Phloem (`DhyYtT1K844`) + ניסוי צובעים פרחים (`y9hprlmck44`) | אנגלית / עברית | FreeAnimatedEducation – לבדוק / משרד החינוך |
| 6.1 מאזן מים באדם | לשתות מים: כמה פשוט, ככה חשוב (`jUb53KqyEnY`) | עברית | אורט, מומלץ באתר משרד החינוך |
| 6.2 מאזן מים בצמח | Travel Inside a Leaf (`pwymX2LxnQs`) | אנגלית | מומלץ באתר משרד החינוך |
| 6.3 מאזן חום | איך זיעה מקררת (`RQLl8w6lZhI`) + איך הגוף מגיב לקור (`RPUIg1vATdQ`) | עברית | מכון דוידסון |
| 6.4 התייבשות ומכת חום | לחות, יובש ועומס חום (`aPAvVnf2WxM`) | עברית | מכון דוידסון |
| 6.5 הגוף כמערכת־על | Human Body Systems (`gEUu-A2wfSE`) | אנגלית | Amoeba Sisters |
| 7.1 מהי טכנולוגיה | What's an Engineer? (`owHF9iLyxic`) | אנגלית | Crash Course Kids |
| 7.2 תכן הנדסי | The Engineering Process (`fxJWin195kU`) | אנגלית | Crash Course Kids |
| 7.3 השפעות הטכנולוגיה | What really happens to the plastic you throw away? (`_6xlNyWPpB8`) | אנגלית | TED-Ed |

## מבנה הקבצים

- `index.html` – מפת הקורס, התקדמות וקוד התקדמות.
- `test.html?level=g7-1` – מבחן שלב (מגריל שאלות מ־`js/bank-g7.js`).
- `js/course-data.js` – רשימת השלבים והשיעורים. שיעור בלי `path` מופיע כ"בהכנה".
- `js/course.js` – נעילות, שקופיות, וידאו, שאלות בדיקה, קוד התקדמות.
- `g7/levelN/lessonM.html` – השיעורים. כל `<section class="slide">` היא שקופית; השקופית האחרונה היא שאלות הבדיקה.
- `g8/` – שיעורים של כיתה ח׳ (נפתחים אחרי מבחן הסיום של ז׳).
