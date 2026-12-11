FROM python:3.12-slim
# Laczy obraz w GHCR z repozytorium projektu (uprawnienia pakietu dziedziczone z repozytorium)
LABEL org.opencontainers.image.source="https://github.com/wiktorpesiek/breach-checker"
# Uzytkownik systemowy bez hasla i bez katalogu domowego - na nim dziala aplikacja
RUN useradd --system --no-create-home appuser
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
# Kod nalezy do root - appuser moze go czytac, ale nie moze go zmienic
COPY app.py .
USER appuser
EXPOSE 5000
CMD ["gunicorn", "--bind", "127.0.0.1:5000", "--workers", "2", "--no-control-socket", "app:app"]