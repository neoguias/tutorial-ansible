# Introducción a Ansible

Laboratorio del tutorial [Tutorial de introducción a Ansible](https://www.neoguias.com/tutorial-ansible/) de Neoguias. Levanta en Docker un nodo de control con Ansible y dos servidores Ubuntu 26.04 con SSH, y configura en ellos nginx con un playbook y con un rol.

## Requisitos

- Docker con Docker Compose.
- Los puertos 18181 y 18182 libres en tu máquina.

## Contenido

- `docker-compose.yml`: el laboratorio (nodo de control `ansintro-control` y los nodos `ansintro-web1` y `ansintro-web2`).
- `lab/`: los Dockerfile de los dos tipos de contenedor.
- `ansible.cfg`, `inventory.yml` e `inventory.ini`: configuración e inventario (el mismo, en YAML y en INI).
- `playbook.yml` y `templates/`: el playbook de una sola pieza.
- `site.yml` y `roles/web/`: el mismo trabajo organizado como rol.
- `group_vars/` y `host_vars/`: variables, con un fichero cifrado con Ansible Vault.

## Uso

1. Levanta el laboratorio. La primera vez construye las imágenes y genera un par de claves SSH de usar y tirar en el volumen `ansintro-keys`.

   ```bash
   docker compose up -d
   ```

2. Crea el fichero con la contraseña de Vault. Es la contraseña del fichero `group_vars/web/vault.yml` de este laboratorio y no sirve para nada más. Git la ignora.

   ```bash
   echo 'ansintro-demo-password' > .vault_pass
   ```

3. Comprueba que el nodo de control llega a los dos servidores.

   ```bash
   docker compose exec control ansible all -m ansible.builtin.ping
   ```

4. Ejecuta el playbook, o el rol, y repite la ejecución para ver `changed=0`.

   ```bash
   docker compose exec control ansible-playbook playbook.yml
   docker compose exec control ansible-playbook site.yml
   ```

5. Mira las páginas.

   ```bash
   curl http://localhost:18181
   curl http://localhost:18182
   ```

6. Pasa el linter.

   ```bash
   docker compose exec control ansible-lint
   ```

## Limpieza

```bash
docker compose down --volumes --rmi all
```

El comando borra los contenedores, la red, el volumen con las claves y las imágenes del laboratorio.
