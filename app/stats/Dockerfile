# image בסיס: Node.js עם גרסה מדויקת, בגרסה הקטנה (alpine)
FROM node:24-alpine

# תיקיית העבודה בתוך ה-image
WORKDIR /app

# קודם מעתיקים את package.json, כדי שהשכבה הבאה תישמר ב-cache
COPY package.json .

# קוד ה-stats לא משתמש בספריות חיצוניות, אז אין כאן npm install
# מעתיקים את הקוד
COPY server.js .

# מתעד שה-stats מאזין בפורט 3000
EXPOSE 3000

# מפעיל את השרת בצורת exec
CMD ["node", "server.js"]
