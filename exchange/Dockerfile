FROM golang:latest

WORKDIR /app

RUN apt-get update && \
    apt-get install -y git

RUN git clone https://gitlab.com/jakinss321/microservice_exchange.git .

RUN go build -o main ./cmd/api

EXPOSE 8080

CMD ["./main"]