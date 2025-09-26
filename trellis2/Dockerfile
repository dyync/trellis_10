# syntax=docker/dockerfile:1
FROM python:3.12-slim

WORKDIR /usr/src/app

# Install git and build tools
RUN apt-get update && apt-get install -y git build-essential

# Use pip cache for faster builds
COPY requirements.txt .
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install --no-cache-dir -r requirements.txt

# Install trellis3d from GitHub
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install --no-cache-dir \
    git+https://github.com/microsoft/TRELLIS.git#subdirectory=trellis3d

COPY . .

EXPOSE 1380

CMD ["python", "app.py"]