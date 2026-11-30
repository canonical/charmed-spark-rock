# Copyright 2024 Canonical Ltd.
# See LICENSE file for licensing details.


# ---------------------------------------------------------------------------
# This is an OCI image for Kyuubi K8s charm.
#
# It is an open source, end-to-end, production ready data platform on top of
# cloud native technologies.
# ---------------------------------------------------------------------------

    ARG KYUUBI_ARTIFACT="https://github.com/canonical/central-uploader/releases/download/kyuubi-1.12.0-ubuntu3/kyuubi-1.12.0-ubuntu3-20261125155127.tgz"
    ARG HIVE_ARTIFACT="https://github.com/Batalex/mirror/releases/download/hive-2.3.10/apache-hive-2.3.10-bin.tar.gz"
    ARG HIVE_256_CHECKSUM="f61349296582415090738ac812de026f3b54253a256c3ed2b2bb3ffe7377fd98"
    ARG HIVE_TARFILE="hive.tar.gz"
    ARG KYUUBI_512_CHECKSUM="55700b479cbe4b7acdec9459af33b761303075079667375021bf1e6f735ea872c6db4e672133dbc31ab3e8429def91bb7f55a7bc485155df06edfd02031551d0"
    ARG KYUUBI_TARFILE="kyuubi.tar.tgz"
    ARG BASE_IMAGE

# --------------------------------------------------------------------------
# Temporary stage to download and extract Kyuubi
# --------------------------------------------------------------------------

    FROM alpine:latest AS downloader

    ARG KYUUBI_ARTIFACT
    ARG HIVE_ARTIFACT
    ARG KYUUBI_512_CHECKSUM
    ARG HIVE_256_CHECKSUM
    ARG KYUUBI_TARFILE
    ARG HIVE_TARFILE

    # Install wget and tar in the temporary image
    RUN apk add --no-cache wget tar

    # Download and verify Kyuubi
    RUN wget -O $KYUUBI_TARFILE $KYUUBI_ARTIFACT
    RUN echo "$KYUUBI_512_CHECKSUM  $KYUUBI_TARFILE" | sha512sum -c -

    # Download and verify Hive
    RUN wget -O $HIVE_TARFILE $HIVE_ARTIFACT
    RUN echo "$HIVE_256_CHECKSUM  $HIVE_TARFILE" | sha256sum -c -

    # Create the target directory and extract the tarball for Kyuubi
    RUN mkdir -p /opt/kyuubi && \
        tar -xzvf $KYUUBI_TARFILE -C /opt/kyuubi --strip-components=1 && \
        rm -rf /opt/kyuubi/extension

    # Create the target directory and extract the tarball for Hive
    RUN mkdir -p /opt/hive && \
        tar -xzvf $HIVE_TARFILE -C /opt/hive --strip-components=1

# --------------------------------------------------------------------------
# Final stage 
# --------------------------------------------------------------------------

    FROM $BASE_IMAGE

    ARG BASE_IMAGE

    USER root

    # Copy the extracted Kyuubi files from the temporary stage
    COPY --from=downloader /opt/kyuubi /opt/kyuubi

    # Copy the extracted Hive files from the temporary stage
    COPY --from=downloader /opt/hive/scripts/metastore/upgrade/postgres /opt/hive/scripts/metastore/upgrade/postgres

    COPY ./bin/kyuubi.sh /opt/pebble/kyuubi.sh
    COPY ./conf/gpu_executor_template.yaml /etc/spark8t/conf/gpu_executor_template.yaml
    COPY ./bin/schematool.sh /opt/hive/bin/schematool.sh
    COPY ./pebble/layers.yaml /var/lib/pebble/default/layers/002-charmed-kyuubi.yaml
    RUN chown _daemon_:_daemon_ /opt/pebble/kyuubi.sh && \
      chown _daemon_:_daemon_ /etc/spark8t/conf/gpu_executor_template.yaml && \
      cp /opt/kyuubi/jars/postgresql* /opt/spark/jars && \
      chown -R _daemon_:_daemon_ /opt/kyuubi/ && \
      chmod -R 750 /opt/kyuubi && \
      sed -i 's/charmed-spark/charmed-spark-kyuubi/g' /.rock/metadata.yaml

    USER _daemon_

    # Provide Default Entrypoint for Pebble
    ENTRYPOINT [ "/bin/pebble", "enter", "--verbose", "--args", "sparkd" ]
