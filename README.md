# Jenkins Ansible Role

An Ansible role to install and configure Jenkins on Amazon Linux 2023.

## Features

- Updates system packages
- Installs Java 17 (Amazon Corretto)
- Adds the official Jenkins repository
- Imports the Jenkins GPG key
- Installs Jenkins
- Starts and enables the Jenkins service

## Requirements

- Amazon Linux 2023
- Ansible 2.15 or later
- SSH access to the target host
- Sudo privileges

## Role Variables

The default variables are defined in `defaults/main.yml`.

| Variable | Default Value | Description |
|----------|---------------|-------------|
| `java_package` | `java-17-amazon-corretto` | Java package to install |
| `jenkins_service` | `jenkins` | Jenkins service name |

## Dependencies

None.

## Example Playbook

```yaml
---
- hosts: jenkins
  become: true

  roles:
    - jenkins
```

## Usage

Run the playbook:

```bash
ansible-playbook -i inventory playbook.yml
```

After installation, access Jenkins using:

```
http://<EC2_PUBLIC_IP>:8080
```

Retrieve the initial administrator password:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

## Tested On

- Amazon Linux 2023
- Ansible Core 2.15

## Author

Dhanush HV

## License

MIT
