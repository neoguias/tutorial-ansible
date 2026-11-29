# Laboratorio de Ansible con Docker

Un laboratorio completo en Docker con un nodo de control que ejecuta Ansible y dos servidores con SSH. Ansible configura nginx en los dos servidores, primero con un playbook de una sola pieza y después con el mismo trabajo organizado como rol, con variables, plantillas, handlers y un fichero cifrado con Ansible Vault.

Usa Ansible core 2.22.0 y ansible-lint 26.11.1 sobre Python 3.14 en el nodo de control, y Ubuntu 26.04 en los servidores, orquestado con Docker Compose.

El tutorial completo, paso a paso, está en Neoguias: [Tutorial de introducción a Ansible](https://www.neoguias.com/tutorial-ansible/).

## Cómo arrancarlo

Levanta el laboratorio. La primera vez construye las imágenes y genera un par de claves SSH de usar y tirar en el volumen `ansintro-keys`, que no se guarda en el repositorio.

```bash
docker compose up -d
```

Crea el fichero con la contraseña de Vault. Es la contraseña del fichero `group_vars/web/vault.yml` de este laboratorio y no sirve para nada más. Git la ignora.

```bash
echo 'ansintro-demo-password' > .vault_pass
```

Comprueba que el nodo de control llega a los dos servidores y ejecuta el playbook o el rol. Repite la ejecución para ver `changed=0`.

```bash
docker compose exec control ansible all -m ansible.builtin.ping
docker compose exec control ansible-playbook playbook.yml
docker compose exec control ansible-playbook site.yml
```

Las páginas de los dos servidores responden en `http://localhost:18181` y `http://localhost:18182`:

```bash
curl http://localhost:18181
curl http://localhost:18182
```

El linter se pasa con:

```bash
docker compose exec control ansible-lint
```

Para borrar los contenedores, la red, el volumen con las claves y las imágenes del laboratorio:

```bash
docker compose down --volumes --rmi all
```

Requiere Docker con Docker Compose y los puertos 18181 y 18182 libres.

## Dónde está cada cosa

- [`docker-compose.yml`](docker-compose.yml): el laboratorio, con el nodo de control `ansintro-control` y los servidores `ansintro-web1` y `ansintro-web2`.
- [`lab/control`](lab/control): el Dockerfile y los requisitos de Python del nodo de control.
- [`lab/node`](lab/node): el Dockerfile y el `entrypoint.sh` de los servidores con SSH.
- [`ansible.cfg`](ansible.cfg): la configuración de Ansible.
- [`inventory.yml`](inventory.yml) e [`inventory.ini`](inventory.ini): el mismo inventario, en YAML y en INI.
- [`playbook.yml`](playbook.yml) y [`templates/index.html.j2`](templates/index.html.j2): el playbook de una sola pieza y su plantilla.
- [`site.yml`](site.yml) y [`roles/web`](roles/web): el mismo trabajo organizado como rol, con tareas, handlers, valores por defecto y plantilla.
- [`group_vars/web`](group_vars/web): las variables del grupo, con `vault.yml` cifrado con Ansible Vault.
- [`host_vars/ansintro-web2.yml`](host_vars/ansintro-web2.yml): las variables propias del segundo servidor.

## Autor

Creado por [Edu Lázaro](https://edulazaro.com) para [Neoguias](https://www.neoguias.com).

## Licencia

Este ejemplo es software libre con [licencia MIT](LICENSE).
