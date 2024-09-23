- long running container
```
docker run -d -it debian:12-slim
```

- distroless container build:
```docker
FROM python:3.11-slim AS build
COPY requirements.txt ./
RUN pip install --disable-pip-version-check -r /requirements.txt && \
  pip install --disable-pip-version-check "psycopg[binary]"
FROM gcr.io/distroless/python3-debian12:debug
COPY --from=build /usr/local/lib/python3.11/site-packages /usr/lib/python3.11/
COPY app/ app/
```