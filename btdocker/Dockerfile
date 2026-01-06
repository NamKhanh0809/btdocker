FROM python:3.9-slim
WORKDIR /app
RUN pip install flask
COPY app.py .
COPY templates ./templates
CMD ["python", "app.py"]