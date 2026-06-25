# service-selinux

SELinux policy for kolla containers via security_opt.

A role to:

1. Add the `--security_opt` flag to all containers that
   do not start with the `--privilege` flag.
2. Optionally apply domain labels to each kolla service container.
3. n thOptionally apply policy rules to each SELinux domain, allowing
   any policy violations to be easily mapped back to the offending
   container.

## Background

## Kolla containers have no boundaries by default

The assumption has been that Docker and the OpenStack containers
run in an unconfined state. In SELinux,this is observed as
"super powered container" mode. A linux admin can determine a container's
running policy state with `ps -eZ` which will display the
user, role, type, and sensitivity of a process. For example:

```
$ ps -eZ | grep node_exporter
    system_u:system_r:spc_t:s0       217056 ?        00:25:54 node_exporter
```
A few things trigger a container to have elevated spc privs upon start.
Two common approaches we've had to date in kolla-ansible include the following:

- Add `--privileged` to a container's start command.
- Start a docker container with `--pid host`

For a clear overview, reference Daniel Walsh's: [My advice on SELinux container
labeling](https://developers.redhat.com/articles/2025/04/11/my-advice-selinux-container-labeling)


## Proposed solution

Create SELinux policy for each OpenStack container giving each container the access it requires, nothing more.

## Considerations

**File system labels:** These are going to be some work on an installation. A container may need shared access with system processes, for example `/var/log/*` or with mounted shared file systems.


## Requirements

For consistency, the security_opt labels match the pattern `kolla_<container_name>_t`.

For example, in the file `kolla-ansible/ansible/roles/prometheus-node-exporters/defaults/main.yml` under prometheus_service.prometheus-node-exporter, there's a value for the container_name:

`container_name: "prometheus_node_exporter"`

The security_opt label attached to the Docker command that launches that container would then be: `kolla_prometheus_node_exporter_t` and the corresponding selinux **domain** variable would be `kolla_prometheus_node_exporter_t`.

**IMPORTANT** The domain variable for a container's policy ***must match the security_opt label exactly***, otherwise SELinux audit logs (in audit.log) will not correctly tag AVC denials for the container, and you will find it very difficult to troubleshoot SELinux issues.


## Testing

Testing modules required:

```text
pytest
oslotest
docker
podman
```

### Tested OSs

- Rocky Linux 10.2
- ansible_os_family == 'RedHat' and ansible_distribution_major_version | int >= 9


## How does all this work?

### The defaults

The already available role vars that manage containers are added to
every service's `{service}/defaults/main.yml`

- When `*_selinux_enable` is `true` (default),
`privileged` evaluates to `false`, meaning containers
run without `--privileged` and rely on SELinux policies.
- When `*_selinux_enable` is `false`, containers run
with `--privileged` for backward compatibility.

### `security_opt` and labels at container creation

**IMPORTANT** A container must be instantiated with an appropriate
`security_opt` label. If an administrator chooses to try to enable
SELinux on an existing deployment, any existing container must
redeployed with the appropriate label applied.
This **WILL** cause some interruption of service as those containers
are deleted and redeployed.

### Helper and bootstrap containers

Although it's possible to force a security_opt label on a service, an
installation may need to force a service to run unconfined via
the `--privileged` tag. Additionally, many services utilize service and
helper containers as setup utilities. The process here is to specify the
correct SELinux domain name for a service container and it's helper
containers. By adding a security_opt label for every container, when an
AVC `denied` happens the correct container can be more easily identified
so a policy rule can be applied to the correct service.

#### For developers

Add bootstrap, init start and stop, and helper container rule sections
to `./defaults`. do this for for each container used to build up or tear down
each service. `./ansible/roles/{service}/defaults/main.yml`

Initial default SELinux policy can be found in
`./ansible/roles/service-selinux/defaults/{service}.yml`

Kolla-ansible will create a policy ruleset for every container it deploys.
If you don't set a policy for a container in Docker, it will run unconfined.

Service roles should include the following vars:

- `{role_name}_selinux_enable: "{{ kolla_{role_name}_selinux_enable | default(true) | bool }}"`
- `privileged: "{{ not {role_name}_selinux_enable | bool }}"`
- `cap_add`  # list ***optional depending on needed privs.***

#### Unconfined if `ipc_mode` or `pid_mode` are set.

If either `ipc_mode` or `pid_mode` are set for a container
then docker will run it unconfined. Podman may play better.
YMMV. TODO.

The `_effective_security_opt()` only checks a system for `privileged. It does
**not** check `pid_mode`. So with `privileged=False` + `pid_mode=host`,
the label is still generated and passed to the container runtime, but the
container will still run unconfined.

Some role may have an additional set of `cap_add` vars available.

#### For admins/operators

**NOTE:** Any container that runs with the `--privileged` tag will ignore any
security_opt label and run in **spc_t** mode! Trying to divine AVC denials from
these unidentifiable processes is difficult. Your best bet is to test your
policy configs on a test environment. A kolla-ansible [All-in-One installation](https://docs.openstack.org/kolla-ansible/latest/user/quickstart.html)
is a good place to start.

### References

- https://docs.docker.com/reference/cli/docker/container/run/#security-opt
- https://kubernetes.io/docs/concepts/security/linux-kernel-security-constraints/


## Docs

### Role Variables of note

- enable_selinux # default = true
- selinux_profile_build_dir  # default = `/etc/selinux/kolla_custom_profiles`
- kolla_selinux_policies_<service> # Set per service in `service-selinux/defaults/<service>.yml`, or decentralized in `<service>/defaults/selinux.yml`

To enable or disable the `selinux` routines:

- **enable_selinux** == <true|false>  # The default is "true".
  - Set to `false` in your site-specific `globals.yml` if your deployment
    environment is not yet ready to handle SELinux maintenance.
  - For kayobe deploys, set `kolla_enable_selinux:` in your environment.

TODO: Variables for service-selinux are organized per service, but
defined on a per-container basis. They're currently found in
`./ansible/roles/service-selinux/defaults/`. A decentralized override
already exists: a role may define its own policies in
`<service>/defaults/selinux.yml`, loaded when `kolla_selinux_policies_<service>`
is not otherwise defined.

- **kolla_<service>_selinux_policies**: There only needs to be one
of these per service, but you can create policy for each individual
service-related item if wanted. For example, prometheus has several
related container services.
You create set a policy domain for each service or helper container.
It's not terribly complicated, just tedious.

For example, these three containerized services get loaded under a
single **prometheus** role, and can be grouped under a similar
selinux domain:

- kolla_prometheus
- kolla_prometheus_node_exporter
- kolla_prometheus_alertmanager

### Hosts and group names vs policy application

An individual policy application depend upon of the service will be
installed as defined in "groups".

See `./docs/EXAMPLE_policies_vars.yml` for an example policy format.

Initially, vars come from files loaded from the `service-selinux/defaults/`
directory. These can and likely should be the provenance of the individual
role maintainers `ansible-kolla/ansible/roles/<role_name>/defaults/main.yml`
defaults as an additional part per container for consistency.

### Installation process

#### bootstrap-servers

  1. service-selinux bootstrap: set SELinux to permissive and create the
  policy build directory; SELinux tooling packages and Docker's
  `selinux-enabled` flag are declared in `group_vars/all/selinux.yml`
  (`redhat_pkg_install`, `docker_custom_config`)
  2. openstack.kolla.baremetal: install the SELinux tooling packages and the
  container runtime, write `/etc/docker/daemon.json` with
  `"selinux-enabled": true`, and start Docker before any container is
  configured

#### deploy

  3. Deploy as usual, or to update for specific container, keystone for
     example, try:

  ```bash
  export ANSIBLE_LOG_PATH=/tmp/kolla-ansible-$(date "+%Y%m%d-%M").log
  kolla-ansible deploy --tags selinux,keystone
```

## TODO: Check these run examples for current correctness

#### Other Correct invocations:

**native kolla-ansible (canonical)**
- `ansible-playbook -i <inventory> site.yml --tags selinux \
  --limit monitoring,control`

**via kayobe (runs site.yml with the selinux tag)**
- `kayobe kolla ansible run site --tags selinux --limit <monitoring-host>`

### Ad hoc runs

The role also supports limit_selinux_services to restrict work to just
a single service, e.g., opensearch, with an ad-hoc playbook available at:
`roles/service-selinux/utils/update_specific_selinux_policies.yml`

...but for a single opensearch.yml defaults change, `--tags selinux` on
site.yml is sufficient -- it detects the ".cil" checksum change
and reinstalls only the stale module with `semodule -i <name>.cil`. Example:

```bash
kolla-ansible reconfigure -e 'limit_selinux_services=["opensearch","nova","kolla_toolbox"]'
```

***Assume inventory is handled or add inventory: *-i /etc/kolla/ansible/inventory/all-in-one* .***

### Customization and updates

#### About `security_opt` defaults

When Kolla builds the docker variables, `security_opt` is pulled from
each container's entry in `<service_name>/defaults/main.yml` or
`bootstrap_service.yml`. If there is a valid array it will be applied
identically as it was written for that container. If no security_opt entry
exists or evaluates to an empty list, the worker will generate and apply a
fallback list containing: `['label=type:kolla_<container_name>_t']`

Container defaults now need a security_opt key/value if a policy is to be
applied, **but** helper containers are another story. A container
build has to have the service's security_opt label applied in the container's
config.

**Note:** If you must override the default security_opt value, you must provide
a complete list of security_opt values, *including*:
- **['label=type:kolla_<container_name>_t']**

Handle these at your own risk.

#### Custom policies in globals or inventory

Custom policies can be placed in `kolla/globals.yml` or
a Kayobe `environment/inventory/group_vars`
or `./host_vars/` file.

As an example, to provide a custom policy for <the_container_name>, you
could add a block similar to this:

```yaml
kolla_selinux_policies_<the_container_name>:
  <the_container_name>:
    enabled: true
    groups:
      - "monitoring"
      - "control"
    description: "Custom SELinux domain for <the_container_name>"
    domain: "kolla_<the_container_name>_t"
    exec_type: "kolla_<the_container_name>_exec_t"
    allow_rules:
      - "port_t (tcp_socket (name_bind name_connect))"

```

WARNING: `domain` and `exec_type` default to `kolla_<key>_t` /
`kolla_<key>_exec_t`, which are derived from the policy key.
This enforces a `kolla_<name>_t` policy name convention. Some
services push containers that have unrelated names (e.g.
loadbalancer: [keepalived, haproxy])
Those containers MUST set `domain` and `exec_type` explicitly
in the policy variables.

When `domain` (or `exec_type`) is set to a value that differs from the
auto-generated `kolla_<container_name>_t` label, add an `interfaces`
typealias so the container's `security_opt` label still resolves to the
domain, e.g.:

```yaml
    interfaces:
      - "typealias kolla_node_exporter_t alias kolla_prometheus_node_exporter_t;"
```

At container start, `_effective_security_opt()` checks that the generated
label type exists in the loaded policy (resolving typealiases) and, if it
does not, skips the label and logs a warning instead of applying a
non-existent domain.

## Give a container policy full permissions

#### THIS IS AN EXAMPLE ONLY - NOT A RECOMMENDATION TO RUN IN PRODUCTION.

How to run a container with unconfined-equivalent privileges WHILE still
writing audit information tagged with its security_opt label.

The idea is to set up a *permissive* domain, not a pile of allow rules.

  1. The container is launched with the security_opt label
     `label=type:kolla_mycontainer_t`. This is auto-generated from
     the container name `mycontainer` by
     module_utils/kolla_container_worker.py::_effective_security_opt()
     _(or set explicitly in the container's own service defaults)_.
  2. `permissive: true` renders `(typepermissive kolla_mycontainer_t)`
     in the CIL module, so the domain is *not enforced*: nothing is blocked,
     giving unconfined-equivalent privileges.
  3. Because the domain is permissive (not silently allowed), every access
     that the enforcing policy would have denied is still written to the
     audit log as an AVC `permissive=1` record, and has the
     security_opt label.

In this scenario, Permissive mode preserves the audit trail
while removing enforcement.
Inert by default: If `enable_mycontainer` is unset (enabled=false) and
`groups` matches no standard inventory group, the role should not render
a CIL and install nothing unless you opt in.

````
kolla_selinux_policies_EXAMPLE_UNCONFINED:
  example_container:
    enabled: "{{ enable_example_container | default(false) | bool }}"
    groups:
      - "control"
      # at your discretion
    description: "EXAMPLE: example_container permissive (unconfined) with full audit logging"
    domain: "kolla_example_container_t"
    exec_type: "kolla_example_container_exec_t"
    # Permissive: log-and-allow. Renders (typepermissive kolla_example_container_t).
    permissive: true
    # No allow rules are needed while permissive (the domain is not enforced).
    # If you later drop `permissive`, add allow_rules here for the accesses you
    # actually want to permit under enforcement.
    allow_rules: []
````

### How to update update policy *only* for specific services

TODO: Check/Test

A full reconfigure takes well over an hour. To just update policy and
hopefully save a little time, we've included a utility playbook you may
be able to run via the command line and include the variables for the
specific package policies. For example, to update prometheus-node-exporter
and  kolla-toolbox policies:

````
bash
ansible-playbook -i ansible/inventory/all-in-one \
  ansible/roles/service-selinux/utils/update_specific_selinux_policies.yml \
  -e 'limit_selinux_services=["prometheus", "kolla_toolbox"]'
````

NOTE: The limit_selinux_services values must match filenames. If the
container name has dashes, substitute underscores instead of dashes
for the name, e.g., `kolla_toolbox`, not *kolla-toolbox*.; and `prometheus`,
not prometheus_node_exporter _(the latter lives inside
defaults/prometheus.yml or in the prometheus role defaults)_.

Any service's `kolla_selinux_policies` can be customized for your
deployments by adding site-specific variable overrides. To enable selinux
for a specific service, you would add service-specific variables for your
service container.

*TODO: Check is still true*:
***Important:*** If a container _does not yet have policy applied_, adding policy ***will redeploy the container and WILL disrupt services***.

### Policy setup gotcha - selinux vs _helper containers_

## Run in Kayobe

Here's an example on how you might update containers only
on the controller nodes:

```bash
kayobe kolla ansible run site --tags selinux --limit your-controllers-*
```

## Dependencies and expectations

- Tested on Rocky Linux and will expect to be able to load a few selinux-related tools for installation and troubleshooting.
- Tested on Rocky 10.2. YMMV.
- Security is hard. Expect things to break.

You can verify with:

```bash
# After bootstrap, before deploy:
rpm -q policycoreutils-python-utils container-selinux
cat /etc/docker/daemon.json
sestatus
```

## After docker install

Check containers with the following:

```bash
docker info | grep -i selinux   # should show "Security Options: selinux"
```

Check if a container started as `--privileged`:

```bash
docker inspect prometheus_node_exporter --format '{{ .HostConfig.Privileged }}'
```

Check all containers:

```bash
docker inspect --format '{{.Name}} | {{ .HostConfig.Privileged }} | {{.HostConfig.SecurityOpt}}' $(docker ps -q) | column -t -s "|"
```


If that returns true, Docker ignores any security_opt labels you might apply and falls back to spc_t. You cannot confine a privileged container with a custom SELinux domain. It doesn't work that way.

### IPC mode and PID mode

Docker is pretty dumb when it comes to SELinux. It's either all-in privileged or it's running a container confined. The "toe in the water" approach where an admin might thing apply IPC or PID mode to a container just gets full superpower ipc_t mode. Pretending ocker does otherwise is a bit of a fantasy. Check your modes with this:

```bash
docker ps --format '{{.Names}}' | xargs -I {} sh -c 'echo "{}: PidMode=$(docker inspect {} --format "{{ .HostConfig.PidMode }}") IpcMode=$(docker inspect {} --format "{{ .HostConfig.IpcMode}}")"'

docker inspect --format '{{.Name}} | {{.HostConfig.SecurityOpt}}' $(docker ps -q) | column -t -s "|"
```

## TODO: Tests

Tests for the security_opt updates are found here:

`tests/kolla_container_tests/test_selinux_security_opt.py`

To run just these tests manually:

```bash
cd <path_to>/kolla-ansible
bash tests/link-module-utils.sh $(pwd)
python -m pytest tests/kolla_container_tests/test_selinux_security_opt.py -v
```

## How to find SELinux violations - denied

**List loaded kolla modules**

- `semodule -l | grep kolla`

**List selinux domain info**

- `seinfo -adomain -x  # list all domains`
- `seinfo --type=kolla_opensearch_t --expand`

**List containers and their security_opt labels:**

`docker inspect --format '{{.Name}} | {{.HostConfig.SecurityOpt}}' $(docker ps -q) | column -t -s "|"`

**Looking for issues**

- `sealert -a /var/log/audit/audit.log`  # This is slow, but detailed.
- `journalctl -t setroubleshoot`

**Get the label for a specific container**

- `semodule -l | grep fluentd`

**Get selinux issues**

- `ausearch -m avc -ts recent`

**Get issue for a specific issue since last boot**

- `ausearch -m avc --start boot | grep kolla_nova_api_t`

**Confirm the type exists in the loaded policy**

- `seinfo -t kolla_neutron_server_t -x`

**Confirm the container is labelled correctly**
- `docker inspect nova_compute --format '{{.HostConfig.SecurityOpt}}'`

**What is a container allowed to do**
Examples:
- `sesearch --allow --source kolla_cinder_api_t`
- `sesearch --allow --source kolla_prometheus_alertmanager_t`
- `sesearch --allow --source kolla_neutron_server_t`

**Domain summary via seinfo**
Show the domain type exists and its attributes
- `seinfo --type=kolla_prometheus_node_exporter_t --expand`


## License

This content follows the parent
[**kolla-ansible** license](../../../LICENSE).

## Author Information

Direct flogging and complaints to Kurt Bendl.


## TODO

- Explain/Code how to remove an allow policy. Expect collisions.
  (Do we destroy the existing domain and create to anew?)
- Determine "non-service" policy opportunities such as
  services on the Ansible control and seed nodes.
- Include scripts to compile audit log data for analysis.
- Ingest audit log AVC into OpenSearch and
  - Build grafana dashboards to analyze.
  - AlertManager alerts for labeled policy violations.

After applying policies, verify with:

    ausearch -m avc -ts recent | audit2allow
    ansible -m shell -a "sestatus" all
    ansible -m shell -a "docker info | grep -i selinux" all
