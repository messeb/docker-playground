FROM python:3.13-alpine

WORKDIR /app
RUN pip install --no-cache-dir pika
COPY producer.py .

# -u disables output buffering so each print() appears immediately in docker logs
CMD ["python", "-u", "producer.py"]
