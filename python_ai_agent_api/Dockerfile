# All comments contain the syntax for the Dockerfile
# FROM image_name:latest_tagname
FROM python:3.13.4-slim-bullseye

ENV PYTHONUNBUFFERED 1

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    libpq-dev \
    gcc \
    python3-dev \
    && rm -rf /var/lib/apt/lists/*
    
# Switch to working dir app and then copy the app files
WORKDIR /app

# COPY (local_folder or files to) container_folder
COPY ./app /app

# Create and activate a new virtual environment
# to isolate local app python packages from the system level packages of the image
RUN python3 -m venv /app/venv

# Activate the virtual environment
RUN . /app/venv/bin/activate

# Upgrade pip to the latest version
RUN pip install --upgrade pip

# Install the required packages from requirements.txt
RUN pip install --no-cache-dir -r requirements.txt