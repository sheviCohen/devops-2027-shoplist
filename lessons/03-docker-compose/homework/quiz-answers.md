# בוחן שיעור 3: שבי כהן

1. ב
2. ג
3. שרת שיושב לפני שרתים אחרים. הוא מקבל את הבקשות מהדפדפן ומעביר כל אחת לסרוויס המתאים.
4. ב
5. היא מגיעה אל ה-backend בנתיב `/products`. Nginx מסיר את `/api/` לפי `proxy_pass http://backend:5000/;`, כי ה-backend לא מכיר את הקידומת הזו.
6. כי הדפדפן לא פונה אליו ישירות. הוא נגיש רק דרך Nginx ברשת הפנימית, וכך פחות דברים חשופים החוצה.
7. `down` מוחק containers ורשת, ושומר את ה-volumes (המידע נשאר). `down -v` מוחק גם את ה-volumes, והמידע נעלם.
8. ב
9. `depends_on` מחכה רק לכך ש-container של מסד הנתונים התחיל, לא לכך שהמסד מוכן לקבל חיבורים. צריך `healthcheck` עם `condition: service_healthy`.
10. ב
11. הראשון הוא volume בשם: Docker מנהל אותו, והוא נשמר בין הרצות. השני הוא bind mount: קובץ מהמחשב שמחובר לתוך ה-container.
12. ב
13. `docker compose config`
14. כי docker-compose.yml נשמר ב-Git וכולם רואים אותו. במקום זה שומרים אותן בקובץ `.env` שלא עולה ל-Git (נכנס ל-`.gitignore`), וקוראים להן עם `${NAME}`.
15. כי ב-nginx.conf יש `proxy_pass http://backend:5000`. כשרצים לבד, אין רשת של Compose, ולכן Nginx לא מוצא את השם `backend` ונופל כבר בהפעלה.
