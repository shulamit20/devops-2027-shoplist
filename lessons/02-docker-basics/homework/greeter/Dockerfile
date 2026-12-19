# בסיס: image של פייתון בגרסה מדויקת, לא latest
FROM python:3.11-slim

# תיקיית העבודה בתוך ה-container
WORKDIR /app

# מעתיקים את תעודת נטפרי לתוך ה-image
COPY netfree.crt /usr/local/share/ca-certificates/netfree.crt
# מעדכנים את רשימת התעודות כדי שהתעודה של נטפרי תוכר
RUN update-ca-certificates

# מעתיקים קודם רק את קובץ התלויות, כדי שה-cache יישמר כשהקוד משתנה
COPY requirements.txt .
# אומרים ל-pip להשתמש בתעודות של המערכת (כולל נטפרי)
ENV PIP_CERT=/etc/ssl/certs/ca-certificates.crt
# התקנת התלויות (flask)
RUN pip install --no-cache-dir -r requirements.txt

# מעתיקים את הקוד אחרי התלויות, כי הוא משתנה הכי הרבה
COPY app.py .

# תיעוד: האפליקציה מאזינה בפורט 8000
EXPOSE 8000

# הרצת האפליקציה בצורת exec, עם סוגריים מרובעים
CMD ["python", "app.py"]
