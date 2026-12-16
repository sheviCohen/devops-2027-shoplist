# תשובות: שיעורי בית 5

## חלק א: מפת ה-cluster

| רכיב | איפה הוא רץ | מה הוא עושה | אנלוגיה (קונדיטוריה) |
|---|---|---|---|
| API server | הנהלה | הדלת היחידה ל-cluster: כל פקודת `kubectl` ורכיב אחר מדברים איתו | הקבלה, שכל ההזמנות עוברות דרכה |
| etcd | הנהלה | מסד נתונים ששומר את המצב הרצוי והמצב הנוכחי של ה-cluster | פנקס ההזמנות |
| scheduler | הנהלה | בוחר לכל pod חדש על איזה node הוא ירוץ | המנהלת ששולחת כל הזמנה לתנור פנוי |
| controller manager | הנהלה | משווה בלי הפסקה בין מה שהוזמן למה שרץ, ומתקן הבדלים | המפקחת שבודקת שיש מספיק עוגות בוויטרינה |
| kubelet | כל node | מפעיל את ה-pods על ה-node שלו ומדווח למנהלת מה מצבם | האופה בתנור, שמדווח על מצב העוגות |
| container runtime | כל node | מריץ את ה-containers עצמם | התנור |
| kube-proxy | כל node | מנתב תנועת רשת אל ה-pods הנכונים לפי ה-Services | השליח שמוביל כל הזמנה לתנור הנכון |
| coredns | pod ב-`kube-system` | הופך שם של Service לכתובת. זה "השם הוא הכתובת" משיעור 4, בתוך Kubernetes | ספר הטלפונים |

## חלק ב: תרחישים

1. **scale.** `kubectl` שולח את הבקשה ל-API server, שמעדכן ב-etcd `replicas: 4`. ה-controller manager רואה שיש 2 במקום 4 ויוצר 2 pods חדשים. ה-scheduler בוחר להם node. ה-kubelet באותו node מפעיל אותם דרך ה-container runtime, ובסוף יש 4 pods ב-Running.
2. **שלוש בלילה.** ה-kubelet מזהה שה-container קרס ומפעיל אותו מחדש באותו pod, בלי שאף אחד יתערב. אם מישהי מוחקת את ה-pod כולו, ה-controller manager רואה שיש פחות עותקים ממה שהוזמן ויוצר pod חדש.
3. **node נכבה.** ה-pods שרצו עליו נחשבים אבודים. ה-controller manager יוצר להם תחליף וה-scheduler מציב אותם ב-nodes הבריאים. ב-Docker Desktop יש node אחד, ולכן כשהמחשב נכבה כל ה-cluster כבוי עד שהוא עולה מחדש.
4. **מהכיתה לענן.** `imagePullPolicy: Never` לא יעבוד, כי ה-image לא נמצא על ה-nodes בענן. צריך להעלות אותו ל-registry ולשנות ל-`IfNotPresent` או `Always`. גם `NodePort` לא מתאים: בענן משתמשים ב-Service מסוג `LoadBalancer` או ב-Ingress.
5. **pod בודד.** `kubectl run` יוצר pod בלי מי שמפקח עליו, ולכן כשנמחק אין מי שיחליף אותו. ל-pod של `web` יש Deployment שמחזיק את מספר העותקים, ולכן הוא חוזר. כדי ש-stats יחזור תמיד, עוטפים אותו ב-Deployment.
