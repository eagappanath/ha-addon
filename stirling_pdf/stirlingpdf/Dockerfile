ARG BUILD_FROM=ghcr.io/hassio-addons/base:14.0.0
FROM ${BUILD_FROM}

COPY --from=ghcr.io/stirling-tools/stirling-pdf:latest /app /app

WORKDIR /app

COPY run.sh /run.sh
RUN chmod a+x /run.sh

EXPOSE 8080

CMD [ "/run.sh" ]
