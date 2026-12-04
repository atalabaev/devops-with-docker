FROM golang:1.16-alpine
WORKDIR /app
COPY . .
RUN CGO_ENABLED=0 go test ./... && CGO_ENABLED=0 go build -o server .
EXPOSE 8080
CMD ["./server"]
