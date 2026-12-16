# image בסיס: Python עם גרסה מדויקת, בגרסה הקטנה (slim)
FROM python:3.11-slim

# תיקיית העבודה בתוך ה-image
WORKDIR /app

# קודם מעתיקים רק את רשימת הספריות, כדי שה-cache יעבוד
COPY requirements.txt .

# מתקינים את הספריות. השכבה הזו נשמרת ב-cache כל עוד requirements.txt לא השתנה
# הדגלים trusted-host נדרשים ברשת עם סינון (כמו נטפרי), שמחליפה את תעודת האבטחה
RUN pip install --no-cache-dir --trusted-host pypi.org --trusted-host files.pythonhosted.org -r requirements.txt

# רק עכשיו מעתיקים את הקוד, שמשתנה הרבה
COPY app.py .

# מתעד שה-backend מאזין בפורט 5000 (לא פותח אותו בפועל)
EXPOSE 5000

# מפעיל את השרת בצורת exec, כדי ש-docker stop יעצור אותו נכון
CMD ["python", "app.py"]
