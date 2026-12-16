# תשובות: שיעורי בית 7

**ד6: האם האפליקציה עבדה כש-image של backend היה שבור?** כן. ה-pod החדש נתקע ב-`ErrImageNeverPull`, אבל שלושת ה-pods הישנים המשיכו לרוץ, ו-`/api/products` החזיר 200.

1. **chart** הוא התבנית, החבילה עם החורים (התיקייה `helm/shoplist`). **release** הוא התקנה אחת שלה ב-cluster, עם שם וערכים משלה. מאותו chart אפשר להתקין כמה releases. בשיעור: ה-chart `shoplist`, וה-release `shop`.
2. ב-Helm ה-namespace נקבע בפקודת ההתקנה (`-n shop --create-namespace`) ונכנס לכל קובץ דרך `{{ .Release.Namespace }}`. לכן קובץ `namespace.yml` קבוע מיותר, והוא היה מכריח את כל ההתקנות לאותו שם.
3. הכול הגיע מ-`values.yaml`. Helm ממזג את הקבצים: ערך שהוגדר ב-`values-big.yaml` מנצח, וכל השאר נשאר מברירת המחדל.
4. כי Kubernetes מחליף pods בהדרגה (rolling update), והוא לא מכבה את הישנים עד שהחדש עובר את ה-readinessProbe. ה-pod החדש מעולם לא הפך מוכן, ולכן הישנים המשיכו לשרת.
5. Rollback הוא שינוי חדש בהיסטוריה: Helm יוצר revision חדש שתוכנו כמו revision 2. ההיסטוריה נשמרת כולה, ואפשר לראות מי שבר ומי תיקן. `Rollback to 2` מופיע בתיאור של revision 4.
6. `helm uninstall` היה מוחק גם את ה-PVC, ועימו את שלושת המוצרים. הפתק `helm.sh/resource-policy: keep` אומר ל-Helm להשאיר אותו.
7. Helm מציב ערך ריק, כי `.Values.backend.replica` לא קיים והוא אינו שגיאה. השורה נהיית `replicas:` ריקה, ו-Kubernetes משתמש בברירת המחדל, 1. מגלים את זה עם `helm template` ובדיקת הפלט, או עם `helm lint`/`--strict`.
8. עם **יותר מ-512Mi זיכרון**, ה-container נהרג (`OOMKilled`) ו-Kubernetes מפעיל אותו מחדש. עם **יותר מליבה אחת של CPU**, הוא רק מואט (throttling) ולא נהרג. הסיבה: CPU אפשר "להאט", זיכרון אי אפשר לקחת בחזרה בלי להרוג.
9. גיבוי הוא משימה שנגמרת ורצה לפי שעון, וזה בדיוק מה ש-CronJob עושה. Deployment מנסה להחזיק pod שרץ לנצח: גם כשהגיבוי הסתיים הוא היה מפעיל אותו שוב ושוב, וגיבוי בלופ אינסופי.
