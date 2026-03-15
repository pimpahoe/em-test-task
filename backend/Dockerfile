FROM python:3.12-slim

# Метаданные
LABEL maintainer="devops-candidate"
LABEL description="Effective Mobile backend service"

# Рабочая директория
WORKDIR /app

# Создаём непривилегированного пользователя
RUN addgroup --system appgroup && adduser --system --ingroup appgroup appuser

# Копируем приложение
COPY app.py .

# Права на файл
RUN chown appuser:appgroup app.py

# Документируем порт
EXPOSE 8080

# Запускаем от непривилегированного пользователя
USER appuser

# Healthcheck
HEALTHCHECK --interval=15s --timeout=5s --start-period=5s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8080/')" || exit 1

# Запуск приложения
CMD ["python", "app.py"]
