# Roadmap

This role is small, stable, and feature-complete: it installs a fixed set of
networking diagnostic tools (`net-tools`, `traceroute`, `nmap`, `iproute2`) on
Ubuntu hosts. It is published to Ansible Galaxy and in **maintenance mode** —
no major changes are planned.

## Maintenance

- Keep the role working against current Ansible and Ubuntu LTS releases.
- Fix any bugs reported via issues.

## Possible Nice-to-Haves

- [ ] Expose the installed package list as a role variable so consumers can
      extend or override the default toolset.
- [ ] Add CI (Molecule + a container) to smoke-test the role on a fresh Ubuntu
      image on each PR.
