# Sprawozdanie - Laboratorium 5

**Autor:** Anna Wójcik

## 1. Treść utworzonego pliku Dockerfile

```dockerfile
# syntax=docker/dockerfile:1
# ETAP 1
# Deklaracja obrazu bazowego "scratch"
FROM scratch as base
ADD alpine-minirootfs-3.23.3-aarch64.tar /

# Ustawienie wersji aplikacji
ARG VERSION=v1.0.0 

# Deklaracja katalogu roboczego
WORKDIR /usr/app

# Generowanie pliku index.html wstrzykując do niego adres IP, nazwę hosta oraz wersję z instrukcji ARG.
RUN HOSTNAME=$(hostname) && \
    IP_ADDR=$(hostname -i) && \
    echo "<h1>Laboratorium 5</h1>" > index.html && \
    echo "<ul>" >> index.html && \
    echo "<li><strong>Adres IP serwera:</strong> $IP_ADDR</li>" >> index.html && \
    echo "<li><strong>Nazwa serwera (Hostname):</strong> $HOSTNAME</li>" >> index.html && \
    echo "<li><strong>Wersja aplikacji:</strong> ${VERSION}</li>" >> index.html && \
    echo "</ul>" >> index.html

FROM nginx:alpine

# Instalacja niezbędnego pakietu curl do realizacji zaplanowanego testu. Nginx alpine domyślnie go nie ma.
RUN apk add --update curl && \
rm -rf /var/cache/apk/*

# Skopiowanie wygenerowanej strony HTML z etapu 1 do katalogu Nginxa
COPY --from=base /usr/app/index.html /usr/share/nginx/html/index.html

# Sprawdzenie poprawności działania aplikacji
HEALTHCHECK --interval=30s --timeout=5s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:80 || exit 1

# Informacja o porcie wewnętrznym kontenera, na ktorym "nasluchuje" aplikacja
EXPOSE 80
```

## 2. Użyte polecenie do budowy obrazu i wynik jego działania
`docker build --build-arg VERSION=v2.0 -t lab5_zadanie .`

![alt text](image-1.png)

## 3. Polecenie uruchamiające serwer
`docker run -d -p 8080:80 --name=test_lab5 lab5_zadanie`

## 4. Polecenie potwierdzające działanie kontenera i poprawne funkcjonowanie opracowanej aplikacji.
`docker ps`

![alt text](image-3.png)
Status "healthy" świadczy o tym, że kontener działa poprawnie. 


## 5. Zrzut ekranu potwierdzający wymaganą funkcjonalność

![alt text](image-2.png)