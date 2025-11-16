# Práctica: Docker + Ansible + Ubuntu

Este proyecto crea 5 servidores Ubuntu en Docker y usa Ansible para automatizar:

- Actualizar paquetes APT
- Crear el usuario `itla`
- Crear la carpeta `/home/itla/app`
- Crear el archivo `hola.txt` en `/home/itla/app`
- Instalar `cowsay` y `htop`

Archivos principales:
- `Dockerfile`: Imagen Ubuntu con SSH y usuario `ansible` con sudo sin password.
- `docker-compose.yml`: 5 contenedores (ubuntu1–ubuntu5).
- `inventario.ini`: hosts y puertos para los 5 servidores.
- `ansible.cfg`: configuración de Ansible e inventario por defecto.
- `playbook.yml`: Playbook con todas las tareas de automatización.
