# Supervisor builds only this wrapper. Keystone and PostgreSQL come from the
# standard multi-arch release image, not the Intel one: without an Intel GPU,
# OpenVINO on CPU needs ~5 GB at startup (seeARMS/keystone#162). run.py passes
# this environment through to Keystone, so inference stays on plain CPU.
#
# Supervisor passes the app's version from config.yaml as BUILD_VERSION, and
# scripts/release.py keeps it equal to the Keystone release, so each app version
# runs that release's image. Builds outside Supervisor use the latest release.
ARG BUILD_VERSION=latest
FROM ghcr.io/seearms/keystone-aio:${BUILD_VERSION}
ENV KEYSTONE_ACCEL_PROVIDER=cpu

COPY run.py /app/ha-run.py
ENTRYPOINT ["python3", "/app/ha-run.py"]
