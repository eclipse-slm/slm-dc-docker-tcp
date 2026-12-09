# SLM Docker-tcp capability (slm-dc-docker-tcp)

Deployment capability of [Eclipse SLM](https://github.com/eclipse-slm/slm): installs / uninstalls Docker with the
Docker API exposed on TCP port 2375 on a resource and deploys / undeploys services described by a Docker Compose file
**via that TCP port**, without an SSH connection to the resource during deploy and undeploy.

> The Docker API on port 2375 is unencrypted and unauthenticated: anyone who can reach the port controls the host.
> Use this capability only in trusted, isolated networks; otherwise use the Docker capability
> ([slm-dc-docker](https://github.com/eclipse-slm/slm-dc-docker)).

## Description

* **Install / uninstall** use the role [`docker`](https://github.com/eclipse-slm/slm-ansible-role-docker) (version
  1.0.11, see `roles/requirements.yml`) with `expose_docker_tcp_port: true`: Docker from the official Docker
  repositories on Ubuntu, Debian, Raspbian and CentOS (dockerd listens on `tcp://0.0.0.0:2375` and the unix socket),
  Docker Desktop on Windows 10. Uninstall removes Docker again.
* **Deploy / update** run in the execution environment (inventory group `tcp`, local connection) and start the Compose
  file as Compose project `<service_id>` with `community.docker.docker_compose_v2` against
  `tcp://<address of the resource>:2375`. Before, the playbook logs in to the Docker registries given as secret
  references and logs out afterwards.
* **Undeploy** removes all containers of the Compose project `<service_id>` together with their volumes and networks,
  also via the Docker API on port 2375.

| Action | Playbook | Connection | Parameters |
|---|---|---|---|
| `INSTALL` (skippable) | `install.yml` | `ssh`, `WinSsh` | none |
| `UNINSTALL` | `uninstall.yml` | `ssh`, `WinSsh` | none |
| `DEPLOY` | `deploy.yml` | `tcp` | `service_id`, `docker_compose_file`, optional `slm_secrets.refs.docker_registry_<i>` |
| `UPDATE` | `deploy.yml` | `tcp` | same as `DEPLOY` |
| `UNDEPLOY` | `undeploy.yml` | `tcp` | `service_id` |

The capability declares `"connection": "tcp"`: its capability service gets the connection type `tcp`, and the SLM
puts the resource of a deploy / undeploy job into the inventory group `tcp` with `ansible_connection: local` and the
address of the resource as `ansible_host`.

Parameters:

* `service_id` (required for deploy, update, undeploy): id of the service instance, used as the Compose project name.
* `docker_compose_file` (required for deploy, update): the Docker Compose file as a mapping (passed as `definition`
  to `community.docker.docker_compose_v2`).
* `slm_secrets.refs.docker_registry_<i>` (optional): `{address, username, password}` of each Docker registry to log in to.
* `docker_tcp_port` (optional, default `2375`): port of the Docker API.

Supported deployment types: `DOCKER_CONTAINER`, `DOCKER_COMPOSE`. The playbooks return no results.

## Usage with Eclipse SLM

Import the capability in the SLM UI under *Resource Management → Capabilities → Import* with the repository URL
`https://github.com/eclipse-slm/slm-dc-docker-tcp` and a tag (e.g. `2.0.0`). The SLM takes the git `ref` of the
playbooks from the imported tag and replaces `${capability.version}` in the image name with it, so the playbooks of tag
`2.0.0` run in `ghcr.io/eclipse-slm/ansible-ee-docker-tcp:2.0.0`.

## Usage without Eclipse SLM

Install with the resource in the group `ssh` (or `winssh`), deploy and undeploy with the resource in the group `tcp`
and a local connection:

```yaml
# inventory.yml
all:
  children:
    ssh:
      hosts:
        device1:
          ansible_host: 192.168.0.10
          ansible_user: admin
    tcp:
      hosts:
        device1-tcp:
          ansible_host: 192.168.0.10
          ansible_connection: local
          ansible_python_interpreter: "{{ ansible_playbook_python }}"
```

```bash
ansible-playbook -i inventory.yml install.yml
ansible-playbook -i inventory.yml deploy.yml -e @vars.yml     # vars.yml: service_id, docker_compose_file
```

Deploy and undeploy need the docker CLI with the compose plugin and the Python packages of
`execution-environment/requirements.txt` on the controller. Either run them in the execution environment image, which
contains everything, or prepare the controller with `roles/setup/tasks/install_client.yml` (Ubuntu / Debian: Docker
repository with keyring file and `Signed-By`, CentOS: Docker repository with GPG check) and install the collections
with `ansible-galaxy collection install -r collections/requirements.yml` and the roles with
`ansible-galaxy role install -r roles/requirements.yml -p roles`.

## Execution environment

The playbooks run in their own execution environment image `ghcr.io/eclipse-slm/ansible-ee-docker-tcp`, defined in
`execution-environment/`:

- `Dockerfile`: starts from `ghcr.io/eclipse-slm/slm-ansible-service/ee-base:2.22-1` (ansible-core 2.22, Python 3.13;
  pinned via `ARG BASE_IMAGE`) and adds the static docker CLI with its compose plugin (from `docker:<version>-cli`,
  `ARG DOCKER_CLI_IMAGE`) and the files below; nothing is installed at job start.
- `requirements.txt` (Python packages), `requirements.yml` (collections), `roles.yml` (roles): exactly what the
  playbooks need. Keep them in sync with `collections/requirements.yml` and `roles/requirements.yml`.

The image is built by `.github/workflows/build-execution-environment.yml` (reusable workflow of
`eclipse-slm/slm-ansible-service`): a tag `X.Y.Z` builds and pushes `ghcr.io/eclipse-slm/ansible-ee-docker-tcp:X.Y.Z`
(and `:X.Y.Z-molecule`), `main` builds `:main`, pull requests only build.

ansible-core 2.22 requires **Python 3.9 or newer on the target hosts** (install / uninstall). Ubuntu 20.04 / 18.04 and
CentOS 8 / 7 are no longer supported. Capability versions up to 1.x were executed by AWX.

## Tests

The playbooks are tested with molecule in the test image `ghcr.io/eclipse-slm/ansible-ee-docker-tcp:<tag>-molecule`
(the execution environment plus molecule and the molecule drivers).

**Container tests** in GitHub Actions (scenario `molecule/container`, workflow `.github/workflows/molecule.yml` with the
shared workflow `molecule-container-test.yml`): on every pull request, on pushes to `main`, weekly and manually. One job
per platform starts a privileged systemd container of the distribution (Docker in Docker) and runs

1. `install.yml` and verify: packages installed, service `docker` active and enabled, the Docker API answers on port
   2375 of the container from the controller,
2. `deploy.yml` with the container added to the group `tcp` like the SLM does (local connection, `ansible_host` = the
   address of the container) and the compose file of `molecule/container/extra-vars.yml`, verify: the container of
   project `<service_id>` runs, answers on port 8080 from the controller, volume and network exist,
3. `undeploy.yml` and verify: containers, volume and network removed, port closed,
4. `uninstall.yml` and verify: packages removed, no `dockerd` running.

Platforms: Ubuntu 22.04 / 24.04 / 26.04, Debian 12 / 13, CentOS Stream 9 / 10. Not tested in containers: registry
login, Windows.

**VM tests on Jenkins** (`Jenkinsfile`, vSphere VMs, Ubuntu 22.04): scenarios `install-ubuntu2204` (role `setup`),
`deploy-ubuntu2204`, `undeploy-ubuntu2204` (role `use`) and `uninstall-ubuntu2204` (role `setup`) in the test image
(`:<tag>-molecule` for tag builds, else `:main-molecule`; `MOLECULE_TEST_IMAGE` overrides). Scenarios for other
platforms (CentOS, Raspbian, Windows) remain but are not run.

## Compatibility

| SLM version | capability version | playbook contract | notes |
|---|---|---|---|
| ≤ 1.4 | 1.0.0 | – | executed by AWX |
| ≥ 1.5.0 | `main` (next release 2.0.0) | 1.0 | executed by the `ansible_service`; ansible-core 2.22 (targets need Python >= 3.9) |

## License

MIT, see [LICENSE](LICENSE).
