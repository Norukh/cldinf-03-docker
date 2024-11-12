# Use an official Node.js runtime as a base image
FROM node:lts-alpine

# Create a non-root user to run the application
RUN addgroup -g 1001 -S webusergroup && \
    adduser -u 1001 -S webuser -G webusergroup

# Set the working directory
WORKDIR /app

# Copy the application code to the working directory
COPY . .

# Install the application dependencies
RUN npm install

# Change ownership of the working directory to the non-root user
RUN chown -R webuser:webusergroup /app

# Switch to the non-root user
USER webuser

# Command to run the application
CMD ["node", "bin/www"]