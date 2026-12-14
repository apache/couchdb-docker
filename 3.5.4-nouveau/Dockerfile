# Licensed under the Apache License, Version 2.0 (the "License"); you may not
# use this file except in compliance with the License. You may obtain a copy of
# the License at
#
#   http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS, WITHOUT
# WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the
# License for the specific language governing permissions and limitations under
# the License.

FROM debian:trixie-slim

LABEL maintainer="CouchDB Developers dev@couchdb.apache.org"

# gpg: rsa8192 2015-01-19 The Apache Software Foundation (Package repository signing key) <root@apache.org>
ENV GPG_COUCH_KEY=390EF70BB1EA12B2773962950EE62FB37A00258D
ENV COUCHDB_VERSION=3.5.4.2

# http://docs.couchdb.org/en/latest/install/unix.html#installing-the-apache-couchdb-packages
# https://github.com/apache/couchdb-pkg/blob/master/debian/README.Debian
RUN set -eux; \
# Add Nouveau user account to make sure the IDs are assigned consistently
    groupadd -g 5984 -r nouveau; \
    useradd -u 5984 -d /opt/nouveau -g nouveau nouveau; \
    \
# Nouveau wants a JRE. tini is for signal handling and zombie reaping
    apt-get update; \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        gnupg \
        openjdk-21-jre-headless \
        tini \
    ; \
    tini --version; \
    \
# Fetch the package repository signing key. curl and gnupg are only needed for this step
    export GNUPGHOME="$(mktemp -d)"; \
    curl -fsSL -o "$GNUPGHOME/keys.asc" https://couchdb.apache.org/repo/keys.asc; \
    gpg --batch --import "$GNUPGHOME/keys.asc"; \
    gpg --batch --export "$GPG_COUCH_KEY" > /usr/share/keyrings/couchdb-archive-keyring.gpg; \
    gpgconf --kill all; \
    rm -rf "$GNUPGHOME"; \
    apt-get purge -y --auto-remove curl gnupg; \
    \
    . /etc/os-release; \
    echo "deb [signed-by=/usr/share/keyrings/couchdb-archive-keyring.gpg] https://apache.jfrog.io/artifactory/couchdb-deb/ $VERSION_CODENAME main" \
        > /etc/apt/sources.list.d/couchdb.list; \
    apt-get update; \
    echo "couchdb-nouveau couchdb-nouveau/enable select false" | debconf-set-selections; \
    DEBIAN_FRONTEND=noninteractive COUCHDB_NOUVEAU_ENABLE=1 apt-get install -y --no-install-recommends \
        couchdb-nouveau="$COUCHDB_VERSION~$VERSION_CODENAME"; \
    rm -rf /var/lib/apt/lists/*; \
    chown -R nouveau:nouveau /opt/nouveau

COPY --chown=nouveau:nouveau nouveau.yaml /opt/nouveau/etc/nouveau.yaml

VOLUME /opt/nouveau/data

# 5987: Nouveau App
# 5988: Nouveau Admin
EXPOSE 5987 5988

# TODO: re-add tini
CMD ["/usr/bin/java", "-server", "-Djava.awt.headless=true", "-Xmx2g", "-jar", "/opt/nouveau/lib/nouveau-1.0-SNAPSHOT.jar", "server", "/opt/nouveau/etc/nouveau.yaml"]
