# Stage 1: install Python dependencies
FROM python:3.11-slim AS build

WORKDIR /build

COPY requirements.txt .
RUN python -m venv /opt/venv && \
    /opt/venv/bin/pip install --no-cache-dir -r requirements.txt


# Stage 2: production image
FROM python:3.11-slim AS final

# Create a non-root user
RUN groupadd --gid 10001 app && \
    useradd --uid 10001 --gid app --create-home --home-dir /home/app --shell /usr/sbin/nologin app

WORKDIR /app

# Copy the virtual environment and application
COPY --from=build /opt/venv /opt/venv
COPY --chown=10001:10001 . .

# Configure Python and Gunicorn
ENV PATH="/opt/venv/bin:$PATH"
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

# Default port: 8000
ARG BIND_PORT=8000
ENV BIND_PORT=${BIND_PORT}
ENV GUNICORN_CMD_ARGS="--bind=0.0.0.0:${BIND_PORT} --workers=2 --keep-alive=0 --access-logfile=-"

USER 10001:10001

EXPOSE 8000

# Health check
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/', timeout=3)"]

# Exec-form command
CMD ["gunicorn", "app:app"]
