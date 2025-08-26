# Step 1: Base Python image
FROM python:3.11-slim AS base

WORKDIR /app

# Install only essential system dependencies (curl for debugging, optional)
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Step 2: Install dependencies in a clean layer
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Step 3: Copy project files (excluding via .dockerignore)
COPY . .

# Step 4: Collect static files
RUN python manage.py collectstatic --noinput

# Step 5: Expose and run with Gunicorn
EXPOSE 8000
CMD ["gunicorn", "ajirinow.wsgi:application", "--bind", "0.0.0.0:8000"]

