FROM debian:bookworm-slim
ARG CORP_CA_B64=""
RUN echo "CORP_CA_B64 length: ${#CORP_CA_B64}"
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates curl
RUN if [ -n "$CORP_CA_B64" ]; then \
      echo "$CORP_CA_B64" | base64 -d > /usr/local/share/ca-certificates/corp-ca.crt \
      && update-ca-certificates; \
    fi
RUN echo "CORP_CA_B64 length: ${#CORP_CA_B64}"; ls -l /usr/local/share/ca-certificates/
RUN curl -fsSI https://go.dev/ >/dev/null && echo "TLS OK"

