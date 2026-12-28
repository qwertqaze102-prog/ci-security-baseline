FROM python:3.15-alpine
RUN addgroup -g 10001 -S app && adduser -u 10001 -S app -G app
WORKDIR /app
COPY app.py .
USER 10001:10001
CMD ["python", "-c", "from app import status; print(status())"]
