# Use the official NVIDIA PyTorch image as the base
# This image comes pre-installed with CUDA, cuDNN, and PyTorch
FROM nvcr.io/nvidia/pytorch:23.10-py3

# Set environment variables
ENV DEBIAN_FRONTEND=noninteractive
ENV PYTHONUNBUFFERED=1

# Install additional system dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    git \
    curl \
    vim \
    htop \
    && rm -rf /var/lib/apt/lists/*

# Set working directory
WORKDIR /workspace

# Copy requirements if they exist (optional, handled by user later)
# COPY requirements.txt .
# RUN pip install --no-cache-dir -r requirements.txt

# Default command
CMD ["bash"]
