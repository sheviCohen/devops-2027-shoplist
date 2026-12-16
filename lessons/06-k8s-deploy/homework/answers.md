# תשובות: שיעורי בית 6

1. Compose נותן ל-image שם לפי שם הפרויקט (`docker-backend`), ואנחנו צריכים שם קבוע שכתוב ב-YAML: `shoplist-backend:local`. בלי `imagePullPolicy: Never`, Kubernetes היה מנסה להוריד את ה-image מ-Docker Hub, לא היה מוצא אותו, והיה נכשל עם `ErrImagePull`.
2. `kubectl get secret postgres-secret -n shoplist -o jsonpath="{.data.POSTGRES_PASSWORD}"` ואז פענוח base64. זה מראה ש-base64 הוא קידוד ולא הצפנה: כל מי שיש לו גישה ל-Secret יכול לקרוא אותו. האבטחה האמיתית באה מהרשאות הגישה ל-cluster.
3. הקובץ `postgres-pvc.yml` (האחסון הקבוע). הפקודה `kubectl delete pvc postgres-pvc -n shoplist` הייתה מוחקת את המוצרים.
4. ה-backend ייכשל בחיבור וינסה שוב, ושום דבר לא יישבר לצמיתות. ה-`readinessProbe` דואג שה-pod לא יקבל בקשות לפני שהוא מוכן: Kubernetes שולח אליו תנועה רק כש-`/health` עונה.
5. שיניתי את ה-selector ל-`backnd`. בדפדפן ה-API הפסיק לענות (502) והרשימה נעלמה, והנורית של backend אדומה. ה-pods של backend לא נפלו, והם נשארו `Running`. `get endpoints backend` הראה `<none>`, כי ה-Service מחפש pods לפי תווית והתווית לא תואמת לאף pod. הבעיה היא בחיבור בין ה-Service ל-pods ולא ב-pods עצמם.
6. משתני סביבה נקראים רק כשה-pod עולה, ולכן pod שכבר רץ לא רואה את השינוי. הפתרון: `kubectl rollout restart deployment/backend -n shoplist`.
7. `shoplist` מופיע ב-`namespace:` בכל הקבצים חוץ מ-`namespace.yml` ובשם ה-namespace שבו (12 מופעים של `namespace: shoplist` ועוד שם ה-Namespace עצמו). להרצת עותק שני ב-`shoplist-test` צריך לשנות את כל הקבצים. זה בדיוק מה ש-Helm פותר בשיעור 7: משתנה אחד במקום עריכה בכל קובץ.
