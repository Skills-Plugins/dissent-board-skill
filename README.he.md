# Dissent Board

> *מועצת מנהלים אדברסרית בת 5 דירקטורים שמפרקת לך את ההצעה לפני שאתה משחרר אותה.
> מאלצת מחלוקת אמיתית, חוות-דעת מבוססות-ראיות, ותפקיד ספקן חובה —
> בנויה כך שהמועצה תחשוף פגמים, לא תייצר קונסנזוס מזויף.*

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-0.2.1-green.svg)](skills/dissent-board/SKILL.md)
[![Claude Code](https://img.shields.io/badge/Claude_Code-Plugin-blueviolet.svg)](https://docs.anthropic.com/en/docs/claude-code)

**🇬🇧 [English README — README.md](README.md)**

---

## למי הסקיל הזה מיועד

אתה עומד לקבל החלטה שתחיה איתה. בחירת ארכיטקטורה, מיגרציית schema, deploy לפרודקשן, ADR שעוד מעט תכניס ל-commit. אתה רוצה ביקורת אמיתית — לא מחמאות של LLM שמאשר כל מה שכתבת.

המשתמש הטיפוסי הוא **מהנדס בכיר, tech lead, או staff engineer** שעובד עם Claude Code (או כל סוכן שתומך בסטנדרט Agent Skills), שיש לו תוכנית לא-טריוויאלית ורוצה לבדוק אותה תחת לחץ — לפני שכותבים קוד, לפני שמריצים מיגרציה, לפני שמשחררים גרסה.

אם ההחלטה שלך הפיכה ב-5 דקות — הסקיל הזה לא בשבילך. אם החזרה ממנה בעוד חצי שנה תעלה לך שבוע עבודה — הוא בדיוק בשבילך.

---

## מה תקבל מ-Session

מסמך Markdown אחד עם:

1. **Action** — מה לעשות עכשיו (משפט אחד בראש).
2. **Verdict** — APPROVED, APPROVED WITH CONDITIONS, APPROVED WITH REVIEW, REJECTED, או ESCALATED.
3. **Blocking concerns** — מה חייב להשתנות לפני שממשיכים, כל אחד עם ציטוט file:line.
4. **Conditions** — בדיקות אופרטיביות שסוגרות כל concern.
5. **Dissent** — נימוק מלא של כל דירקטור שמצביע נגד הרוב.
6. **Auditor findings** — בדיקות calibration, evidence, veto-validity, hard-rule.
7. **Skeptic report** — שלושה סיכונים קונקרטיים שהספקן מצא בהצעה שלך.

Session אמיתי מסתיים באחת מ-3 הרגשות: *"אני משחרר עם ביטחון"* (APPROVED), *"כמעט שיחררתי משהו שבור — טוב שבדקתי"* (REJECTED), או *"זה דורש החלטה אנושית, לא רזולוציה אוטומטית"* (ESCALATED).

---

## הבעיה שהסקיל פותר

כשאתה מבקש מ-LLM "תתנהג כמועצה של 5 מומחים ותבחן את ההצעה הזו", מקבלים תבנית כשלון צפויה:

- **התכנסות (Convergence)** — כל 5 ה"דירקטורים" מאשרים, כי סוכנים מקבילים חולקים אותו אימון ואותה הטיה
- **ריצוי (Sycophancy)** — המועצה אומרת לך מה אתה רוצה לשמוע, כי ההצעה עצמה מטה את התשובה
- **תיאטרון** — ההצבעה נראית רצינית, אבל הציונים שרירותיים ולא קשורים לממצאים
- **חציית גבולות דומיין** — כל דירקטור מחווה דעה על הכל; אף אחד לא מעמיק בשום דבר
- **קריסת תיקו** — כשהבורד לא מסכים, tiebreaker אוטומטי (בד"כ "הארכיטקט מנצח") מבטל בשקט את אי-ההסכמה

Dissent Board נבנה כדי לחסל את כל החמש.

---

## מה הסקיל אוכף

| לחץ | משקל-נגד |
|---|---|
| התכנסות | Phase 2 cross-examination — כל דירקטור חייב למצוא חולשה קונקרטית בנימוק של דירקטור אחר, או שהסבב מבוטל |
| ריצוי | כל ממצא דורש `file:line` או ציטוט; טענות לא נתמכות נמחקות ע"י ה-Auditor |
| תיאטרון | סבב Auditor נפרד בודק שהציונים מכוילים לפי החומרה של ה-concerns |
| חציית דומיין | לכל דירקטור יש סעיף Out-of-Bounds מפורש; veto מחוץ לדומיין מסומן כלא תקף |
| קריסת תיקו | אין tiebreaker אוטומטי — תיקו עולה לאדם עם דו"ח קיטוב מלא |
| היעדר ספקן | דירקטור אחד מוקצה כ-Skeptic ומחויב להעלות ≥ 3 סיכונים קונקרטיים |
| עקיפת hard-rule | פרופילי הדירקטורים מצהירים על חוקים קשיחים; ה-Auditor אוכף אותם |

---

## לפני ואחרי

| בלי Dissent Board | עם Dissent Board |
|---|---|
| "כל 5 המומחים מסכימים — נראה מצוין." | דירקטור אחד מוצא פגם קבור שההצעה הסתירה; ההצבעה הופכת ל-4-1 עם veto |
| concerns גנריים ("סיכון של scale", "צריך עוד tests") | concerns מצטטים `src/api/items.ts:42` ומציטים את השורה שנשברת |
| ציון 8/10 עם שלושה concerns חמורים | ה-Auditor מסמן calibration failure; הציון חייב להיות מוגן מחדש |
| "האם לשחרר?" → "כן" | "האם לשחרר?" → "לא, עד שיסגרו 3 ה-blocking concerns" |
| תיקו נפתר בשקט על-ידי הקול הכי רם | תיקו עולה לאדם עם דו"ח קיטוב מלא |
| אבטחה מסומנת בתור "תיזהר מפגיעויות" | האבטחה מטילה veto עם CWE מזוהה, נתיב קלט, וקובץ remediation |
| LLM מהזה commit hash שלא קיים | ה-Auditor מריץ `git log`, מוחק את הטענה הלא-נתמכת, ומתעד את המחיקה |

---

## הפרוטוקול

ארבע פאזות. אף פאזה לא אופציונלית במצב Full.

```
PHASE 1 — Independent Assessment        (parallel × 5)
   ↓
PHASE 2 — Cross-Examination             (parallel × 5)
   ↓
PHASE 3 — Final Vote                    (parallel × 5)
   ↓
PHASE 4 — Audit & Resolution            (1 Auditor pass)
```

כל דירקטור בוחן עצמאית, אחר כך רץ שוב עם 4 הערכות האחרים כקלט, ומחויב למצוא לפחות חולשה אחת קונקרטית בנימוק של אחד מהאחרים. אחר כך, Auditor נפרד בודק calibration, evidence, veto validity, ו-hard rules — ומפיק את ה-resolution.

וריאנט **Fast Pass** מצמצם את הפאזות המקביליות ל-pass יחיד רב-עדשתי לבדיקות פחות-קריטיות. Fast Pass נקרא במפורש; ברירת המחדל היא Full.

ראה [`SKILL.md`](skills/dissent-board/SKILL.md) לפרוטוקול המלא.

---

## 5 הדירקטורים

| Director | דומיין | סמכות Veto |
|---|---|---|
| **CA** — Chief Architect | תכנון מערכת, scalability, technical debt | Breaking changes, שימוש בלתי-מוגבל במשאבים, מיגרציות הורסות-schema |
| **CPO** — Chief Product Officer | ערך למשתמש, scope, עדיפויות | Scope ≥ פי 2 מהמפרט, פיצ'ר ללא בעיית-משתמש ברורה |
| **CSO** — Chief Security Officer | AuthN, מידע, קלט, compliance | דליפת מידע, עקיפת auth, סודות בקוד, קלט לא-מהימן ל-sink רגיש |
| **COO** — Chief Operations Officer | היתכנות, עלות, deployment, rollback | אין rollback על פעולה הרסנית, עלות בלתי-מוגבלת, SPOF |
| **CXO** — Chief Experience Officer | שמישות, נגישות, מסע | WCAG AA נכשל ב-critical path, אין גישת מקלדת |

Veto בתוך הדומיין של הדירקטור חוסם אישור — אפילו בהצבעה של 4-1 — אלא אם האדם מבטל ידנית. Veto מחוץ לדומיין מסומן כלא-תקף ע"י ה-Auditor.

כל פרופיל דירקטור מלא נמצא ב-[`skills/dissent-board/directors/`](skills/dissent-board/directors/) (פרופילים באנגלית, גם הם מבוססי-ראיות).

**טופולוגיית הבורד ב-v0.x:** קבועה ב-5 דירקטורים. טופולוגיה הניתנת לשינוי (תפקידים מותאמים, משקלים מותאמים) מתוכננת ל-v1.0.

---

## תפקיד ה-Skeptic

דירקטור אחד מוקצה כ-Skeptic בכל session, לפי זיקת דומיין:

| סוג ההצעה | Skeptic |
|---|---|
| רגיש אבטחתית (auth, data, PII) | CSO |
| ארכיטקטורה / תכנון מערכת / מיגרציות | CA |
| פיצ'ר עם פני-משתמש / UX | CXO |
| תפעולי / infra / deploy / עלות | COO |
| מוצרי / scope / עדיפויות | CPO |
| מעורב / לא ברור | מועלה לאדם לקבוע |

ה-Skeptic חייב להעלות ≥ 3 סיכונים קונקרטיים עם ראיות. *"נראה לי בסדר"* פוסל את ה-Skeptic pass ומחייב הרצה מחדש עם framing אדברסרי חזק יותר.

---

## ה-Auditor

ה-pass השישי — לא מצביע. רק מאמת את הבורד.

| בדיקה | מה היא עושה |
|---|---|
| **Calibration** | הציון חייב להתאים לחומרת ה-concerns. ציון 8 עם שני concerns ברמת BLOCKING — מסומן. |
| **Evidence** | כל טענה חייבת להוביל ל-`file:line` או ציטוט. טענות לא נתמכות נמחקות. טענות בעלות-השפעה (כמו commit hashes) נבדקות ב-`git log`. |
| **Veto validity** | Veto מחוץ לדומיין של הדירקטור מסומן כלא-תקף. |
| **Hard-rule check** | חוקים קשיחים פר-דירקטור נאכפים (לדוגמה: CPO לא יכול לאשר ללא user role מוגדר; CXO לא יכול לאשר עם WCAG BLOCKING על ה-critical path). |

ה-Auditor צובר את ההצבעה (המתוקנת) ומפיק את ה-resolution הסופי.

---

## עלות

Session של הבורד הוא bounded. הפרוטוקול מצהיר על תקרות עליונות כדי שאתה תוכל לתכנן token budget, זמן, ועלות.

| Mode | Max LLM invocations | עלות טיפוסית של הצעה |
|---|---|---|
| **Full** | 16 (5 + 5 + 5 + 1) | משמעותית — הצעות גדולות יכולות לעלות כמה דולרים ל-session |
| **Fast Pass** | 3 (1 multi-lens + 1 multi-vote + 1 Auditor) | בערך 1/5 מ-Full |

**תקרה קשיחה:** 20 קריאות LLM ל-session. מעבר לכך, הסוכן מסלים לאדם.

כשבספק — תתחיל ב-Fast Pass כדי לוודא שההצעה מצדיקה את הבורד המלא.

---

## מתי לקרוא לבורד

| לקרוא | לא לקרוא |
|---|---|
| החלטות deploy לפרודקשן | "האם לשנות שם משתנה?" |
| מיגרציות schema | העדפות סטייל |
| ADRs / החלטות ארכיטקטורה | סקריפטים זמניים |
| הצעות פיצ'רים חדשים (לא-טריוויאליים) | פרוטוטיפים מהירים |
| שינויי API שוברים | החלטות בלי downside אמיתי אם טועים |
| flows רגישים-אבטחתית | משימות עם תשובה נכונה יחידה |
| בחינת תוכניות לפני ביצוע | כל מקום שאתה רוצה אישור, לא ביקורת |

אם אתה קורא על משהו מ-"לא לקרוא", הסקיל מסרב לכנס את הבורד ומציע סקירה של דירקטור יחיד במקום.

---

## התקנה — החלטה מהירה

| הסביבה שלך | להשתמש ב- |
|---|---|
| **Claude Code (CLI)** | אופציה A — התקנת plugin (מומלץ) |
| **Claude.ai (web/desktop)** | אופציה B — paste ל-Skills |
| **Cursor IDE** | אופציה G — חוק `.cursor/rules` |
| **Codex CLI** | אופציה H — bundled skill |
| **Project-scoped (שיתוף עם הצוות)** | אופציה D — `.claude/skills/` בריפו |
| **בלי installer / מינימלי** | אופציה F — paste של תוכן `CLAUDE.md` |
| **אחר / מתקדם** | ראה אופציות A–H למטה |

---

## אופציות התקנה

### אופציה A — Claude Code Plugin (מומלץ)

ב-session של Claude Code, הרץ:

```
/plugin marketplace add Skills-Plugins/dissent-board-skill
/plugin install dissent-board@dissent-board
```

הסקיל מותקן גלובלית בכל sessions של Claude Code מיד.

### אופציה B — Claude.ai (Web & Desktop)

1. כנס ל-**claude.ai → Customize → Skills**
2. לחץ **+** → **Create skill**
3. הדבק את תוכן [`skills/dissent-board/SKILL.md`](skills/dissent-board/SKILL.md) לעורך
4. תן לזה שם `dissent-board` ושמור
5. הפעל

להפעלת הבורד המלאה ב-Claude.ai, גם הדבק את חמשת פרופילי הדירקטורים מ-[`skills/dissent-board/directors/`](skills/dissent-board/directors/) כקבצי skill נוספים.

### אופציה C — Personal install (לכל הפרויקטים שלך)

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/Skills-Plugins/dissent-board-skill.git \
  ~/.claude/skills/dissent-board
```

**מארחים משותפים / רב-דיירים:** רשומות ה-session תחת `.claude/board-sessions/` יורשות את ה-umask שלך. במארח משותף עם משתמשים אחרים, הקשח הרשאות במפורש:

```bash
chmod 700 ~/.claude/
chmod 600 ~/.claude/board-sessions/*.md
```

ראה [`SECURITY.md`](SECURITY.md) למודל האיומים המלא של retention/persistence.

### אופציה D — Project install (שיתוף עם הצוות)

```bash
mkdir -p .claude/skills
git clone https://github.com/Skills-Plugins/dissent-board-skill.git \
  .claude/skills/dissent-board
git add .claude/skills/
git commit -m "chore: add Dissent Board skill"
```

### אופציה E — One-liner (בלי git)

הורד רק את קובץ הסקיל הראשי:

```bash
mkdir -p ~/.claude/skills/dissent-board && \
  curl -o ~/.claude/skills/dissent-board/SKILL.md \
  https://raw.githubusercontent.com/Skills-Plugins/dissent-board-skill/main/skills/dissent-board/SKILL.md
```

ה-one-liner מתקין רק `SKILL.md`. חמשת פרופילי הדירקטורים לא יהיו זמינים — השתמש באופציה A, C, או D לפעולה מלאה.

### אופציה F — CLAUDE.md paste (התקנה אפס, עובד בכל מקום)

הקובץ [`CLAUDE.md`](CLAUDE.md) מכיל את המתודולוגיה המלאה ללא YAML frontmatter — מוכן ל-paste ישיר לכל פרויקט.

1. העתק את תוכן [`CLAUDE.md`](CLAUDE.md)
2. הדבק לקובץ `CLAUDE.md` בפרויקט שלך (מזג עם תוכן קיים אם צריך)

מתאים לסביבות בלי טעינת skills.

### אופציה G — Cursor IDE

העתק את חוק ה-Cursor המחויב לפרויקט שלך:

```bash
mkdir -p .cursor/rules
curl -o .cursor/rules/dissent-board.mdc \
  https://raw.githubusercontent.com/Skills-Plugins/dissent-board-skill/main/.cursor/rules/dissent-board.mdc
```

ראה [`CURSOR.md`](CURSOR.md) להתקנה, הפעלה ופתרון תקלות מלא של Cursor.

### אופציה H — Codex CLI

סקיל תואם Codex מצורף ב-[`skills/dissent-board`](skills/dissent-board), כולל [`agents/openai.yaml`](skills/dissent-board/agents/openai.yaml) למטא-דאטה של Codex.

```bash
mkdir -p ~/.codex/skills
cp -R skills/dissent-board ~/.codex/skills/
```

הפעל מחדש את Codex, ואז קרא במפורש עם `$dissent-board`.

ראה [`CODEX.md`](CODEX.md) להתקנה, הגדרה ופתרון תקלות מלא של Codex.

---

## איך להשתמש

לאחר התקנה, אתה יכול לקרוא ל-Dissent Board על כל החלטה high-stakes:

> "Apply dissent-board to this plan."
>
> "Get adversarial review on this proposal."
>
> "Convene the board for this migration."
>
> "Tear this design apart before I commit to it."

הסקיל מופעל אוטומטית על ביטויים כמו *board review*, *dissent board*, *expert deliberation*, *tear this proposal apart*, ו-*get adversarial review*.

ל-Fast Pass בבדיקות פחות-קריטיות:

> "Run a fast pass dissent board on this."

### שפת הפלט

**הפלט של הבורד יוצר בשפה שלך**. כתוב את ההצעה ואת הקריאה בעברית — וקבל בחזרה את ה-resolution prose, section headers, Action line, חששות, ו-dissent, הכל בעברית.

קבועי הפרוטוקול נשארים באנגלית בכל מצב — verdict values (`APPROVED`, `REJECTED`, `ESCALATED`), זיהויי דירקטורים (`CA`, `CPO`, `CSO`, `COO`, `CXO`), רמות חומרה (`BLOCKING`, `HIGH`, `MEDIUM`, `LOW`), ציטוטי `file:line`, וקוד מצוטט. זה כדי שכלים אוטומטיים יוכלו לפענח את הפלט בכל שפה.

בורד שמחזיר אנגלית למשתמש דובר-עברית כשל במשתמש שלו — גם אם הניתוח נכון.

הערה: ביטויי הטריגר עצמם נשארים באנגלית (לדוגמה "Apply dissent-board"). הפלט שאתה מקבל בחזרה הוא בשפה שלך.

---

## בדיקת התקנה

התחל session של Claude Code וקרא לבורד על הצעה אמיתית:

```
Apply dissent-board to this plan: [paste plan]
```

התגובה צריכה:
- לזהות חמש הערכות של דירקטורים, כל אחת עם ראיות `file:line`
- להציג Phase 2 cross-examination שבה לפחות דירקטור אחד משנה או מגן על עמדתו (במצב Full)
- להפיק resolution מובנה עם **Action**, vote, conditions, dissent, ו-Auditor findings

### אם הסקיל לא נטען

אם אתה מקבל תגובה גנרית של "looks good" בלי מבנה דירקטורים, הסקיל לא נטען. שחזור:

1. הרץ `/plugins` ב-Claude Code.
2. וודא ש-`dissent-board @ dissent-board` נמצא בלשונית **Installed** ומופעל.
3. אם הוא לא ברשימה, חזור על ההתקנה (אופציה A למעלה).
4. אם הוא ברשימה אבל מושבת, הפעל אותו והפעל מחדש את Claude Code.
5. אם הוא רשום ומופעל אבל הסקיל עדיין לא מופעל, אכוף התקנה נקייה (ראה **עדכון → Fallback** למטה).

### אם הבורד מחזיר 5-0 APPROVE בכל פעם

זה convergence failure — הסקיל נטען אבל לא מבצע. בד"כ ההצעה קטנה מדי לפרוטוקול; נסה Fast Pass על הצעה ממשית. אם זה עדיין מפיק אישור פה-אחד על החלטה אמיתית, ה-Skeptic framing ב-`directors/<role>.md` הרלוונטי צריך חידוד — פתח issue.

---

## מדדי הצלחה

כך תדע שהסקיל עושה את שלו, אחרי כמה sessions:

| מדד | איך נראית הצלחה | איך נראה כישלון |
|---|---|---|
| **התפלגות verdict** | תערובת של APPROVED, APPROVED WITH CONDITIONS, REJECTED, ESCALATED בין sessions | 100% APPROVED — convergence failure |
| **שינויי verdict ב-Phase 2** | לפחות דירקטור אחד משנה עמדה ברוב ה-sessions הלא-טריוויאליים | אפס שינויים — Phase 2 הוא תיאטרון |
| **Auditor flags** | בעיות calibration, evidence, veto-validity, או hard-rule צפות ברוב ה-sessions | אפס flags — Auditor לא מעורב |
| **סיכוני Skeptic** | ה-Skeptic מוצא סיכונים שלא ראית בעצמך | ה-Skeptic מעלה concerns גנריים שכבר רשמת |
| **תוצאה על העבודה שלך** | לפחות שינוי אחד שלא שיחררת בגלל הבורד | הבורד מעולם לא שינה החלטה |

אם אחרי 5–10 sessions אמיתיים אינך יכול להצביע על אף אחד מהסימנים החיוביים, הסקיל לא מצדיק את העלות שלו. פתח issue עם פלט session מטוטלל, ונבחן.

---

## עדכון

כשגרסה חדשה משוחררת, עדכן דרך מנהל ה-plugins של Claude Code:

1. ב-Claude Code, הרץ `/plugins`
2. עבור ללשונית **Installed**
3. בחר ב-**`dissent-board @ dissent-board`** (הקש Enter לפרטים)
4. בחר **"Update now"**
5. סגור את Claude Code לחלוטין ופתח מחדש

### Fallback — אכוף התקנה נקייה

**Windows (PowerShell):**

```powershell
Remove-Item -Recurse -Force "$env:USERPROFILE\.claude\plugins\cache\dissent-board"
Remove-Item -Recurse -Force "$env:USERPROFILE\.claude\plugins\marketplaces\eliranpv11-dissent-board-skill*"
```

**macOS / Linux:**

```bash
rm -rf ~/.claude/plugins/cache/dissent-board
rm -rf ~/.claude/plugins/marketplaces/eliranpv11-dissent-board-skill*
```

ואז התקן מחדש דרך אופציה A.

---

## תאימות

- Claude Code (CLI) — פרוטוקול מלא עם dispatch מקבילי של sub-agents
- Claude.ai (Web & Desktop) — fallback של בידוד סדרתי
- Cursor IDE — חוק פרוטוקול, ביצוע single-context
- Codex CLI — bundled skill עם `agents/openai.yaml`
- כל סוכן שתומך בסטנדרט Agent Skills הפתוח

על פלטפורמות בלי בידוד sub-agent, הפרוטוקול מבוצע סדרתית עם החלפת תפקידים בין הדירקטורים. עמידות-התכנסות נמוכה יותר במצב הזה — המצב המקבילי-מבודד ב-Claude Code הוא ההגדרה החזקה ביותר.

---

## תרומה

אם אתה רוצה לתרום תיקונים, לחדד פרופילי דירקטורים, או להציע שינויים בפרוטוקול — ראה [`CONTRIBUTING.md`](CONTRIBUTING.md) (באנגלית) לרשימת בדיקת drift שמשמרת את הפרוטוקול עקבי בין הקבצים.

---

## מבנה הקבצים

```
dissent-board-skill/
├── README.md                              ← התיעוד באנגלית
├── README.he.md                           ← הקובץ הזה
├── CLAUDE.md                              ← Drop-in לכל CLAUDE.md
├── CURSOR.md                              ← מדריך Cursor IDE
├── CODEX.md                               ← מדריך Codex CLI
├── EXAMPLES.md                            ← דוגמאות sessions
├── CONTRIBUTING.md                        ← רשימת drift לתורמים
├── CHANGELOG.md                           ← היסטוריית גרסאות
├── SECURITY.md                            ← מודל איומים + נימוק persistence
├── LICENSE                                ← MIT
├── .claude-plugin/
│   ├── marketplace.json                   ← רישום ב-marketplace
│   └── plugin.json                        ← Plugin manifest
├── skills/
│   └── dissent-board/
│       ├── SKILL.md                       ← הפרוטוקול (canonical)
│       ├── directors/                     ← 5 פרופילי דירקטורים
│       │   ├── chief-architect.md
│       │   ├── chief-product-officer.md
│       │   ├── chief-security-officer.md
│       │   ├── chief-operations-officer.md
│       │   └── chief-experience-officer.md
│       └── agents/
│           └── openai.yaml                ← Codex metadata
└── .cursor/
    └── rules/
        └── dissent-board.mdc              ← חוק Cursor IDE
```

---

## Tradeoff

הפרוטוקול הזה מטה לכיוון של **חשיפת פגמים על פני הגעה לקונסנזוס**, ולכיוון של **עומק על פני מהירות**. להחלטות טריוויאליות או פרוטוטיפים מהירים — אל תקרא. להחלטות שתחיה איתן שנה — תפעיל את הכל.

אם כל session מסתיים ב-APPROVE פה-אחד בלי dissent ובלי Auditor flags, הבורד ב-convergence failure. הורדת temperature של המודל לא תפתור — חידוד framing של ה-Skeptic יפתור.

---

## License

MIT — ראה [LICENSE](LICENSE)
