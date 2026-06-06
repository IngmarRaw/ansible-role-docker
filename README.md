# Ansible Role: Docker

Deze role installeert Docker Engine op Ubuntu volgens de officiële Docker-installatiemethode voor Ubuntu.

De role voert de volgende stappen uit:

1. Verwijdert conflicterende Docker packages.
2. Installeert benodigde packages zoals `ca-certificates` en `curl`.
3. Maakt `/etc/apt/keyrings` aan.
4. Downloadt de officiële Docker GPG key.
5. Voegt de officiële Docker apt repository toe.
6. Installeert Docker Engine packages.
7. Start en enabled de Docker service.
8. Voegt opgegeven gebruikers toe aan de Docker groep.

## Voorbeeld

```yaml
- name: Installeer Docker
  hosts: all
  become: true

  roles:
    - role: ingmarrenses.docker
      vars:
        docker_users:
          - testuser