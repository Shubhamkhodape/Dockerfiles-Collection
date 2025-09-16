FROM golang:1.21 as build
WORKDIR /app
COPY . .
RUN go build -o goapp

FROM alpine:3.18
WORKDIR /root/
COPY --from=build /app/goapp .
EXPOSE 8080
CMD ["./goapp"]