# Verwende ein offizielles golang:1.23-alpine AS build
FROM golang:1.23-alpine AS build
# Setze das Arbeitsverzeichnis innerhalb des Containers
WORKDIR /app
# Kopiere den Anwendungscode in das Arbeitsverzeichnis
COPY . .
# Kompiliere die Go-Anwendung statisch
RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o cldinf-api-app


# Verwende ein minimales Alpine-Image als Basis für die endgültige Anwendung
FROM alpine:latest AS prodcution
# Installiere notwendige Pakete
RUN apk add --no-cache ca-certificates
# Erstelle einen nicht-root Benutzer und Gruppe "apiuser"
RUN addgroup -S apiusergroup && adduser -S apiuser -G apiusergroup
# Setze das Arbeitsverzeichnis für den nicht-root Benutzer
WORKDIR /app
# Kopiere die kompilierte Anwendung aus dem Build-Image
COPY --from=build /app/cldinf-api-app .
# Ändere den Besitzer der Anwendungsdateien auf den nicht-root Benutzer
RUN chown -R apiuser:apiusergroup /app
# Schalte auf den nicht-root Benutzer um
USER apiuser
# Befehl zum Ausführen der Anwendung
CMD [ "./cldinf-api-app" ]