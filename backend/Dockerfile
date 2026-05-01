FROM python:3.11-slim

RUN useradd -m -u 1000 appuser

RUN apt-get update && apt-get install -y curl && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY app.py .
RUN chown -R appuser:appuser /app

EXPOSE 8080
USER appuser

CMD ["python", "app.py"]