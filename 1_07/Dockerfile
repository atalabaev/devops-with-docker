FROM ubuntu:24.04
RUN apt-get update && apt-get install -y curl
WORKDIR /app
COPY script.sh /app/script.sh
CMD ["bash", "/app/script.sh"]
