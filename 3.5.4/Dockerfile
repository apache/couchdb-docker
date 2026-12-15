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

# gpg: rsa8192 2015-01-19 The Apache Software Foundation (Package repository signing key) <root@apache.org>
ENV GPG_COUCH_KEY=390EF70BB1EA12B2773962950EE62FB37A00258D
ENV COUCHDB_VERSION=3.5.4.2

# http://docs.couchdb.org/en/latest/install/unix.html#installing-the-apache-couchdb-packages
# https://github.com/apache/couchdb-pkg/blob/master/debian/README.Debian
RUN set -eux; \
# Add CouchDB user account to make sure the IDs are assigned consistently
    groupadd -g 5984 -r couchdb; \
    useradd -u 5984 -d /opt/couchdb -g couchdb couchdb; \
    \
# tini is for signal handling and zombie reaping
# see https://github.com/apache/couchdb-docker/pull/28#discussion_r141112407
    apt-get update; \
    apt-get install -y --no-install-recommends ca-certificates curl gnupg tini; \
    tini --version; \
    \
# Fetch the package repository signing key. gnupg is only needed for this step
    export GNUPGHOME="$(mktemp -d)"; \
    curl -fsSL -o "$GNUPGHOME/keys.asc" https://couchdb.apache.org/repo/keys.asc; \
    gpg --batch --import "$GNUPGHOME/keys.asc"; \
    gpg --batch --export "$GPG_COUCH_KEY" > /usr/share/keyrings/couchdb-archive-keyring.gpg; \
    gpgconf --kill all; \
    rm -rf "$GNUPGHOME"; \
    apt-get purge -y --auto-remove gnupg; \
    \
    . /etc/os-release; \
    { \
        echo 'Types: deb'; \
        echo 'URIs: https://apache.jfrog.io/artifactory/couchdb-deb/'; \
        echo "Suites: $VERSION_CODENAME"; \
        echo 'Components: main'; \
        echo 'Signed-By: /usr/share/keyrings/couchdb-archive-keyring.gpg'; \
    } > /etc/apt/sources.list.d/couchdb.sources; \
    apt-get update; \
    echo "couchdb couchdb/mode select none" | debconf-set-selections; \
    DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        couchdb="$COUCHDB_VERSION~$VERSION_CODENAME"; \
    apt-get dist-clean; \
    \
# The Nouveau search server runs from the separate -nouveau image. Its jars
# can't run here without a JRE, so don't ship them
    rm -rf /opt/couchdb/nouveau /opt/couchdb/etc/nouveau.yaml; \
# Undo symlinks to /var/log and /var/lib
    rmdir /var/lib/couchdb /var/log/couchdb; \
    rm /opt/couchdb/data /opt/couchdb/var/log; \
    mkdir -p /opt/couchdb/data /opt/couchdb/var/log; \
    chown couchdb:couchdb /opt/couchdb/data /opt/couchdb/var/log; \
    chmod 777 /opt/couchdb/data /opt/couchdb/var/log; \
# Remove file that sets logging to a file
    rm /opt/couchdb/etc/default.d/10-filelog.ini; \
# Check we own everything in /opt/couchdb except the code (owned by root)
# Matches what we do in docker-entrypoint.sh
    find /opt/couchdb \
        \( -path /opt/couchdb/bin -o -path '/opt/couchdb/erts-*' -o -path /opt/couchdb/lib \
            -o -path /opt/couchdb/releases -o -path /opt/couchdb/share \) -prune \
        -o \! \( -user couchdb -group couchdb \) -exec chown -f couchdb:couchdb '{}' +; \
# Setup directories and permissions for config. Technically these could be 555 and 444 respectively
# but we keep them as 755 and 644 for consistency with CouchDB defaults and the docker-entrypoint.sh.
    find /opt/couchdb/etc -type d ! -perm 0755 -exec chmod -f 0755 '{}' +; \
    find /opt/couchdb/etc -type f ! -perm 0644 -exec chmod -f 0644 '{}' +; \
# only local.d needs to be writable for the docker-entrypoint.sh
    chmod -f 0777 /opt/couchdb/etc/local.d; \
# backwards compat
    ln -s usr/local/bin/docker-entrypoint.sh /docker-entrypoint.sh

# Add configuration
COPY --chown=couchdb:couchdb 10-docker-default.ini /opt/couchdb/etc/default.d/
COPY --chown=couchdb:couchdb vm.args /opt/couchdb/etc/

COPY docker-entrypoint.sh /usr/local/bin/
ENTRYPOINT ["tini", "--", "/docker-entrypoint.sh"]

VOLUME /opt/couchdb/data

# 5984: Main CouchDB endpoint
# 4369: Erlang portmap daemon (epmd)
# 9100: CouchDB cluster communication port
EXPOSE 5984 4369 9100
CMD ["/opt/couchdb/bin/couchdb"]
