FROM python:3.11-slim

WORKDIR /app

RUN pip install --no-cache-dir \
    streamlit \
    requests \
    pandas

COPY . .

EXPOSE 8501

CMD ["streamlit", "run", "app.py"]
