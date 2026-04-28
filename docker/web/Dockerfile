# Use Node.js Alpine for a small, efficient image
FROM node:20-alpine

# Install a simple static server
RUN npm install -g serve

# Set working directory
WORKDIR /app

# The project files will be mounted via volumes
# But we can copy package.json if it exists in the future
# COPY package*.json ./
# RUN npm install

# Expose the default port
EXPOSE 3000

# Start the server
CMD ["serve", "-s", ".", "-l", "3000"]
