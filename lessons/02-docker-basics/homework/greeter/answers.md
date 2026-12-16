# תשובות: שיעורי בית 2

1. `docker build -t greeter:v1 lessons/02-docker-basics/homework/greeter`
   (`-t` נותן שם ותגית, והנתיב בסוף הוא תיקיית ה-build.)

2. `docker run -d -p 9000:8000 --name greeter greeter:v1`
   (`-d` רץ ברקע, `-p 9000:8000` מחבר פורט 9000 במחשב לפורט 8000 ב-container.)

3. מוסיפים `-e GREETING=Shalom` לפני שם ה-image:
   `docker run -d -p 9000:8000 --name greeter -e GREETING=Shalom greeter:v1`

4. `{"message":"Shalom, Rivka!"}`

5. שינוי ב-`app.py` מבטל את ה-cache משלב `COPY app.py .` והלאה, ורק הוא ירוץ מחדש.
   שלבי `FROM`, `WORKDIR`, `COPY requirements.txt` ו-`RUN pip install` יסומנו `CACHED`,
   כי `requirements.txt` לא השתנה. זו הסיבה שהעתקנו את הקוד אחרי ההתקנה.
