1. ירוצו 2 containers, אחד לכל service. ייבנו 2 images (אחד לכל service), אבל הם זהים בתוכן, כי שניהם נבנים מאותו Dockerfile.
2. http://localhost:9001/hello/Rivka מחזיר {"message": "Shalom, Rivka!"}, ו-http://localhost:9002/hello/Rivka מחזיר {"message": "Hello, Rivka!"}.
3. במחשב יש רק פורט 9001 אחד, ושני תהליכים לא יכולים להאזין לאותו פורט. אבל לכל container יש רשת משלו, כמו מחשב נפרד, ולכן בשניהם greeter יכול להאזין ל-8000 בלי התנגשות.
4. מוסיפים service שלישי:

```yaml
  greeter-fr:
    build:
      context: ../../02-docker-basics/homework/greeter
    environment:
      GREETING: Bonjour
    ports:
      - "9003:8000"
```

5. greeter לא שומר שום מידע: כל מה שהוא צריך נמצא ב-image ובמשתנה הסביבה, ואם ה-container נמחק לא הולך לאיבוד כלום. ל-postgres יש נתונים (המוצרים) שחייבים לשרוד מחיקה של ה-container, ולכן הוא צריך volume.
