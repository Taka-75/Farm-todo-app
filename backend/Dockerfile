FROM python:3

WORKDIR /user/src/app
COPY requirements.txt ./

RUN pip install -no-cache-dir --upgrade -r ./requirements.txt

expose 3001

CMD ["python", "./src/server.py" ]