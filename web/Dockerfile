ARG NODE_VERSION=lts
FROM node:${NODE_VERSION}-alpine

# Create a non-root user to run the application
RUN addgroup -g 1001 -S webusergroup && \
    adduser -u 1001 -S webuser -G webusergroup

# Use production node environment by default.
ENV NODE_ENV=production

WORKDIR /app

# Copy the rest of the source files into the image.
COPY . .

# Download dependencies as a separate step to take advantage of Docker's caching.
# Leverage a cache mount to /root/.npm to speed up subsequent builds.
# Leverage a bind mounts to package.json and package-lock.json to avoid having to copy them into
# into this layer.
RUN npm i --omit=dev

# Change ownership of the working directory to the non-root user
RUN chown -R webuser:webusergroup /app

# Switch to the non-root user
USER webuser

# Expose the port that the application listens on.
EXPOSE 8000

# Run the application.
CMD ["node", "bin/www"]