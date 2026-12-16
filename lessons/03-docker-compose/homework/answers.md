# תשובות: שיעורי בית 3

1. ירוצו 2 containers, אחד לכל service. Compose בונה גם 2 images בשמות נפרדים (`homework-greeter-he` ו-`homework-greeter-en`), כי כל service מקבל image משלו, אף שהם נבנים מאותו Dockerfile ומאותה תיקייה. בפועל הבנייה השנייה מהירה כי היא משתמשת ב-cache.
2. הכתובת `http://localhost:9001/hello/Rivka` תחזיר `Shalom, Rivka!`, והכתובת `http://localhost:9002/hello/Rivka` תחזיר `Hello, Rivka!`.
3. פורט במחשב הוא משאב אחד: שני תהליכים לא יכולים להאזין לאותו פורט באותו מחשב. כל container הוא סביבה מבודדת עם רשת משלו, ולכן בתוכו אפשר להשתמש באותו פורט (8000) בלי התנגשות.
4. מוסיפים service חדש:
   ```yaml
   greeter-fr:
     build:
       context: ../../02-docker-basics/homework/greeter
     environment:
       GREETING: Bonjour
     ports:
       - "9003:8000"
   ```
5. greeter לא שומר שום מידע: הוא רק מחזיר ברכה, ואפשר להפעיל אותו מחדש בלי לאבד כלום. postgres שומר את המוצרים בדיסק, ובלי volume הם נמחקים עם ה-container.
