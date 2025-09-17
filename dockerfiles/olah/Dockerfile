FROM python:3.12 AS olah
RUN useradd --create-home olah
USER olah
WORKDIR /home/olah/
ENV PATH="${PATH}:/home/olah/.local/bin"
RUN pip install brotli
RUN pip install olah==0.4.1
EXPOSE 8090
CMD ["olah-cli", "--host", "0.0.0.0", "--port", "8090"]
HEALTHCHECK --interval=30s --timeout=30s --start-period=5s --retries=3 CMD [ "curl", "127.0.0.1:8090" ]
