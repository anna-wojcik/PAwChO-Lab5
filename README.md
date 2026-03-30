# Sprawozdanie - Laboratorium 5

**Autor:** Anna Wójcik

## 1. Treść utworzonego pliku Dockerfile

```dockerfile
# ETAP 1
# Deklaracja obrazu bazowego "scratch"
FROM scratch as base
ADD alpine-minirootfs-3.23.3-aarch64.tar /

# Deklaracja katalogu roboczego
WORKDIR /usr/app

# Kopiowanie kodu aplikacji do wewnątrz obrazu
COPY ./index.html ./

# Ustawienie wersji aplikacji z domyślną wartością
ARG VERSION=v1.0.0 

# Zmienna ARG istnieje tylko podczas budowania obrazu.
RUN sed -i 's/${{VERSION}}/'"${VERSION}"'/g' index.html

# ETAP 2
FROM nginx:alpine

# Instalacja niezbędnego pakietu curl do realizacji zaplanowanego testu, a następnie usunięcie pamięci podręcznej (cache) 
RUN apk add --update curl && \
    rm -rf /var/cache/apk/*

# Skopiowanie pliku HTML 
COPY --from=base /usr/app/index.html /usr/share/nginx/html/index.html

# Należy powielić ustawienie wersji aplikacji z domyślną wartością
ARG VERSION=v1.0.0 

# Aby zmienna ARG była widoczna dla aplikacji w trakcie jej działania, należy ją przypisać do zmiennej środowiskowej ENV
ENV VERSION=${VERSION}

# Sprawdzenie poprawności działania aplikacji
HEALTHCHECK --interval=30s --timeout=5s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:80 || exit 1

# Informacja o porcie wewnętrznym kontenera, na ktorym "nasluchuje" aplikacja
EXPOSE 80

# Domyśle polecenie przy starcie kontenera. Pobranie aktualnego IP oraz Hostname uruchomionego kontenera, podmienienie ich w pliku HTML, a na koniec uruchomiony jest nginx
CMD HOSTNAME=$(hostname) && \
    IP_ADDR=$(hostname -i) && \
    sed -i 's/${{ip}}/'"$IP_ADDR"'/g' /usr/share/nginx/html/index.html && \
    sed -i 's/${{hostname}}/'"$HOSTNAME"'/g' /usr/share/nginx/html/index.html && \
    nginx -g 'daemon off;'

```

## 2. Użyte polecenie do budowy obrazu i wynik jego działania
`docker build --build-arg VERSION=v2.0 -t lab5_zadanie .`

![alt text](image-4.png)

## 3. Polecenie uruchamiające serwer
`docker run -d -p 8080:80 --name=test_lab5 lab5_zadanie`

## 4. Polecenie potwierdzające działanie kontenera i poprawne funkcjonowanie opracowanej aplikacji.
`docker ps`

![alt text](image-5.png)
Status "healthy" świadczy o tym, że kontener działa poprawnie. 


## 5. Zrzut ekranu potwierdzający wymaganą funkcjonalność

![alt text](image-6.png)