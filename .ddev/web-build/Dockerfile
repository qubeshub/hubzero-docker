## #ddev-generated
## You can copy this Dockerfile.example to Dockerfile to add configuration
## or packages or anything else to your webimage
## These additions will be appended last to DDEV's own Dockerfile
RUN echo "deb [trusted=yes] http://packages.hubzero.org/deb julian-deb8 main" > /etc/apt/sources.list.d/hubzero.list

RUN curl -L https://packages.hubzero.org/deb/hubzero-signing-key.asc -o /etc/apt/keyrings/hubzero-signing-key.asc

RUN apt-get update
RUN apt-get install -y hubzero-solr

# HubZero mail gateway (see mailgateway-start.sh and the README's "Email gateway" section).
# The gateway scripts themselves are mounted from ./mnt/mailgateway by docker-compose.mailgateway.yaml.
RUN DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
    exim4-daemon-light spamc python3-mysqldb python3-pycryptodome swaks
COPY mailgateway-start.sh /usr/local/bin/mailgateway-start.sh
RUN chmod 755 /usr/local/bin/mailgateway-start.sh
