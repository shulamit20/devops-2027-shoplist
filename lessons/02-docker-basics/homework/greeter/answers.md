1. docker build -t greeter:v1 lessons/02-docker-basics/homework/greeter
2. docker run -d --name greeter -p 9000:8000 greeter:v1
3. docker run -d --name greeter -p 9000:8000 -e GREETING=Shalom greeter:v1
4. {"message": "Shalom, Rivka!"}
5. רק השלב של COPY app.py ירוץ מחדש, כי שם יש את השינוי בקוד. השלבים שלפניו (FROM, COPY requirements.txt, RUN pip install) יסומנו CACHED, כי הם לפני השינוי.
