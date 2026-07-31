# קובץ אחד, כל הסוכנים: הוראות משותפות לעוזרי קוד מבוססי AI

## הבעיה

אם אתם עובדים עם יותר מעוזר קוד AI אחד (Claude Code, Codex CLI, Cursor, Windsurf או כל שילוב), כנראה שכבר נתקלתם בזה: לכל כלי יש קובץ הגדרות משלו להוראות פרויקט (`CLAUDE.md`, `AGENTS.md`, `.cursorrules` וכו'), ולשמור אותם מסונכרנים זה סיוט.

מעדכנים כלל בקובץ אחד, שוכחים את השני, ועכשיו שני הסוכנים מתנהגים שונה על אותו קוד. גרוע מזה: כשסוכן אחד מייצר פלט שסותר את ההנחות של השני, אתם מבזבזים זמן על דיבוג של בעיית עקביות שלא הייתה צריכה להתקיים.

## הפתרון: מקור אמת אחד

הדפוס פשוט:

1. **כתבו קובץ הוראות קאנוני אחד.** קראו לו `AGENTS.md` (או כל שם שמתאים לכם). הקובץ מכיל הכל: מי הסוכן, איך הוא אמור להתנהג, אילו מוסכמות לעקוב אחריהן, מה לקרוא לפני ואחרי משימות.

2. **הפנו כל כלי אחר אליו.** לכל כלי AI יש מנגנון משלו:
   - **Claude Code**: `CLAUDE.md` תומך ב-includes דרך `@AGENTS.md`. כל ה-`CLAUDE.md` שלכם יכול להיות שורה אחת: `@AGENTS.md`
   - **Codex CLI**: קורא `AGENTS.md` ישירות מ-root הפרויקט (בלי הגדרה נוספת)
   - **Cursor**: `.cursorrules` יכול להפנות לתוכן או לשכפל אותו
   - **כלים אחרים**: רובם תומכים בצורה כזו או אחרת בהוראות ברמת פרויקט

התוצאה: קובץ אחד לתחזוקה, כמה סוכנים שמתנהגים אחיד.

## מה נכנס לקובץ המשותף

מבנו את ה-`AGENTS.md` סביב הסעיפים האלה (התאימו לצרכים שלכם):

### זהות והקשר
מי הסוכן בפרויקט הזה? על מה הפרויקט? איזה ידע תחומי חשוב?

```markdown
## Identity
You are a coding assistant for [project]. 
The project is [brief description].
Domain terms: [list key terms the agent should know]
```

### כללים ומגבלות
התנהגויות לא-ניתנות-למשא-ומתן. דברים שהסוכן חייב תמיד או אף פעם לעשות.

```markdown
## Rules
1. Never modify config files without explicit approval
2. All user-facing text must be in [language]
3. Always run tests before reporting a task as complete
4. Log every output to [location]
```

### פרוטוקול עבודה
מה הסוכן צריך לעשות לפני ואחרי כל משימה. זה הסעיף הכי חזק כי הוא יוצר התנהגות עקבית בין כלים.

```markdown
## Before Every Task
1. Read [state file] to understand recent activity
2. If the task mentions a specific [entity], check [entity registry] first

## After Every Task
1. Append a one-line summary to [activity log]
2. Save output to [output directory]
3. Ask for feedback
```

### פקודות / יכולות זמינות
מה הסוכן יודע לעשות, מאורגן כפקודות או pipelines.

```markdown
## Available Commands
| Command    | What it does              |
|------------|---------------------------|
| /build     | Build the project         |
| /test      | Run test suite            |
| /deploy    | Deploy to staging         |
```

### יכולות ספציפיות לכלי
כשלסוכנים שונים יש יכולות שונות (למשל, אחד עם גישה ל-GPU, אחר עם גישה לאינטרנט), תעדו את זה בבירור.

```markdown
## Local-Only Capabilities
Things only the local agent can do:
- Image generation (GPU required)
- File system access
- Run dev servers

## Cloud-Only Capabilities
Things only the cloud/API agent can do:
- Web search
- Send notifications
```

### מצב משותף
אם כמה סוכנים חולקים workspace, הגדירו איך הם מתקשרים.

```markdown
## Shared State
- Activity log: [path] (both agents append here, read before working)
- Format: [YYYY-MM-DD HH:MM] [agent-id] Type: summary
- Maximum 30 lines (archive older entries when appending)
```

## יתרונות

**נקודת תחזוקה אחת.** משנים כלל פעם אחת, הוא חל בכל מקום. אין סחיפה בין כלים.

**עקביות סוכנים.** בין אם פותחים Claude Code או Codex CLI, הסוכן עוקב אחרי אותן מוסכמות, משתמש באותה טרמינולוגיה, ומייצר פלט באותו פורמט.

**הכשרה.** חברי צוות חדשים קוראים קובץ אחד כדי להבין איך סוכנים מתנהגים בפרויקט. בלי חיפוש בכמה קבצי הגדרות.

**מודעות בין-סוכנית.** כשכמה סוכנים חולקים יומן פעילות (כפי שמוגדר בקובץ המשותף), כל סוכן יודע מה השני עשה. סוכן A יכול לקרוא שסוכן B כבר חקר נושא, ולדלג על עבודה כפולה.

**ניידות.** אם מחליפים כלי מחר, ההוראות עוברות בלי שכתוב. הכלי החדש קורא את אותו קובץ (או שההגדרות שלו מפנות אליו).

**בקרת גרסאות.** קובץ אחד ב-git אומר היסטוריה אחת, blame אחד, diff אחד. אפשר לעקוב בדיוק מתי התנהגות השתנתה ולמה.

## חסרונות / פשרות

**גודל קובץ.** ככל שהפרויקט גדל, `AGENTS.md` יכול להתארך. כל סוכן טוען את כל הקובץ לחלון ההקשר, וצורך טוקנים גם על סעיפים לא רלוונטיים למשימה הנוכחית. פתרון: דפוס "קרא לפי דרישה" שבו הקובץ הראשי מכיל מצביעים קצרים, והסוכנים קוראים תיעוד מפורט רק כשעובדים באותו תחום.

**המכנה המשותף הנמוך ביותר.** לכלים שונים יש יכולות שונות. הוראות שנכתבו לכלי הכי פחות מסוגל עלולות לא לנצל את מלוא היכולות של הכלי החזק ביותר. פתרון: סעיף "יכולות" שמפרט מה כל סוג סוכן יכול ולא יכול לעשות.

**תחביר include משתנה.** לא כל כלי תומך ב-`@include` או הפניות לקבצים באותה צורה. חלקם ידרשו שכפול תוכן. פתרון: גם שיתוף חלקי (80% משותף, 20% ספציפי לכלי) עדיף על שכפול מלא.

**צימוד.** שינוי שנועד לשפר התנהגות של סוכן אחד עלול להשפיע בלי כוונה על אחר. פתרון: בדקו שינויים עם שני הסוכנים לפני commit.

**מאמץ הקמה ראשוני.** כתיבת קובץ הוראות משותף טוב דורשת מחשבה. זו השקעה שמחזירה את עצמה בשבועות, לא בשעות.

## התהליך: צעד אחרי צעד

### שלב 1: מיפוי ההוראות הקיימות
אספו כל קובץ הוראות שיש לכם (`CLAUDE.md`, `.cursorrules`, פרומפטים מותאמים וכו'). זהו מה משותף לעומת מה שספציפי לכלי.

### שלב 2: כתיבת AGENTS.md
צרו `AGENTS.md` אחד ב-root הפרויקט. התחילו עם הסעיפים למעלה. התחילו מינימלי. תמיד אפשר להוסיף עוד.

### שלב 3: חיבור כל כלי

**Claude Code:**
```markdown
<!-- CLAUDE.md -->
@AGENTS.md
```
זהו. Claude Code יטען את `AGENTS.md` כהוראות הפרויקט.

**Codex CLI:**
שימו `AGENTS.md` ב-root הפרויקט. Codex CLI קורא אותו אוטומטית.

**כלים אחרים:**
בדקו בתיעוד של הכלי איך מגדירים קבצי הוראות ברמת פרויקט, והפנו ל-`AGENTS.md` או הקימו מנגנון סנכרון.

### שלב 4: הוספת מצב משותף (אופציונלי)
אם מריצים כמה סוכנים על אותו קוד, הוסיפו יומן פעילות משותף. הגדירו את הפורמט ב-`AGENTS.md` ודאגו שכל סוכן יכתוב אליו.

### שלב 5: איטרציה
הגרסה הראשונה לא תהיה מושלמת. עקבו אחרי איך הסוכנים מתנהגים, שימו לב היכן הם סוטים, ועדכנו את הקובץ המשותף. הקובץ הוא מסמך חי.

## פרומפט להתחלה

השתמשו בפרומפט הזה עם כל עוזר AI כדי לייצר `AGENTS.md` מותאם לפרויקט שלכם:

---

```
I want to create a shared instruction file (AGENTS.md) for my project that multiple AI coding assistants will read (Claude Code, Codex CLI, and potentially others).

About my project:
- Project name: [name]
- What it does: [brief description]
- Tech stack: [languages, frameworks]
- Team size: [how many people + AI agents work on this]
- Languages used in communication: [e.g., English, mixed English/Spanish]

Current pain points:
- [e.g., "agents don't follow our naming conventions"]
- [e.g., "output format is inconsistent between tools"]
- [e.g., "agents don't know about our domain-specific terms"]

I need the AGENTS.md to include:
1. Identity section: who the agent is in this project's context
2. Rules: non-negotiable behaviors (list any you already have)
3. Workflow protocol: what to do before and after every task
4. Available commands/skills (if any)
5. Shared state mechanism: how multiple agents stay aware of each other's work

Constraints:
- The file should be under 200 lines to start (can grow later)
- Use clear markdown structure
- Write rules that are testable/observable, not vague
- Include a "read on demand" pattern for detailed docs (pointers, not full content)

Please generate the AGENTS.md file, then explain what each section does and how to wire it up to Claude Code (via CLAUDE.md) and Codex CLI.
```

---

## התובנה המרכזית

הערך האמיתי הוא לא בפורמט הקובץ. הוא ב**פרוטוקול**. כשמגדירים "לפני כל משימה, קרא X; אחרי כל משימה, כתוב ל-Y," יוצרים מערכת הפעלה קלילה לסוכני ה-AI. הקובץ המשותף הוא רק ה-bootloader.

תתחילו קטן. קובץ אחד, שני סוכנים, שלושה כללים. תרחיבו רק כשמרגישים חיכוך.
