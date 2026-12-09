# Execution environment of this capability: the Eclipse SLM base image plus exactly the collections, roles, Python
# packages and tools the playbooks of this repository use. The SLM ansible_service runs every job of this capability in
# this image and installs nothing at job start. Built and pushed by .github/workflows/build-execution-environment.yml.
# deploy.yml / undeploy.yml run on the controller (group tcp, local connection) and talk to the Docker API of the host
# via TCP, so the image also contains the static docker CLI and its compose plugin (community.docker.docker_compose_v2).
ARG BASE_IMAGE=ghcr.io/eclipse-slm/slm-ansible-service/ee-base:2.22-1
ARG DOCKER_CLI_IMAGE=docker:29.10.1-cli

FROM ${DOCKER_CLI_IMAGE} AS docker-cli

FROM ${BASE_IMAGE}

USER root
COPY --from=docker-cli /usr/local/bin/docker /usr/local/bin/docker
COPY --from=docker-cli /usr/local/libexec/docker/cli-plugins/docker-compose /usr/local/libexec/docker/cli-plugins/docker-compose
COPY requirements.txt requirements.yml roles.yml /tmp/ee/
# An empty list (no entry below `collections:` / `roles:`) installs nothing.
RUN set -e; \
    docker --version; docker compose version; \
    if grep -qvE '^\s*(#|$)' /tmp/ee/requirements.txt; then \
        pip install --no-cache-dir -r /tmp/ee/requirements.txt; fi; \
    if grep -qE '^\s+- ' /tmp/ee/requirements.yml; then \
        ansible-galaxy collection install -r /tmp/ee/requirements.yml -p "$ANSIBLE_COLLECTIONS_PATH"; fi; \
    if grep -qE '^\s+- ' /tmp/ee/roles.yml; then \
        ansible-galaxy role install -r /tmp/ee/roles.yml -p "$ANSIBLE_ROLES_PATH"; fi; \
    chmod -R a+rX /usr/share/ansible; \
    rm -rf /tmp/ee /root/.ansible
USER 1000:0
