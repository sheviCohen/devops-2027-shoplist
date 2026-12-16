# image בסיס: Python עם גרסה מדויקת, לא latest
FROM python:3.11-slim

# תיקיית העבודה בתוך ה-image
WORKDIR /app

# מעתיקים קודם רק את רשימת הספריות, כדי שה-cache יעבוד
COPY requirements.txt .

# מתקינים את Flask. נשמר ב-cache כל עוד requirements.txt לא השתנה
# הדגלים trusted-host נדרשים ברשת עם סינון (כמו נטפרי), שמחליפה את תעודת האבטחה
RUN pip install --no-cache-dir --trusted-host pypi.org --trusted-host files.pythonhosted.org -r requirements.txt

# מעתיקים את הקוד אחרי ההתקנה
COPY app.py .

# השרת מאזין בפורט 8000 (מתועד בלבד, לא פותח אותו)
EXPOSE 8000

# מפעיל את השרת בצורת exec
CMD ["python", "app.py"]
