# image בסיס: שרת Nginx קטן, עם גרסה מדויקת
FROM nginx:1.30-alpine

# קובצי האתר: מה שהדפדפן מקבל
COPY index.html app.js style.css /usr/share/nginx/html/

# הגדרות Nginx: מגיש את האתר ומעביר /api/ ל-backend ול-stats
COPY nginx.conf /etc/nginx/conf.d/default.conf

# מתעד שהאתר מאזין בפורט 80
EXPOSE 80

# אין CMD: Nginx יורש אותו מה-image שממנו התחלנו
