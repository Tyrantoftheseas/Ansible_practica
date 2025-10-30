# Práctica de Ansible - Automatización de Servidores

Proyecto de DevOps que automatiza la configuración de 5 servidores Ubuntu usando Ansible y Docker.

## 🎯 Objetivo

Automatizar las siguientes tareas en 5 servidores Ubuntu:
- ✅ Actualizar paquetes APT del sistema
- ✅ Crear usuario `itla`
- ✅ Crear carpeta `/home/itla/app`
- ✅ Crear archivo `hola.txt` en la carpeta app
- ✅ Instalar aplicaciones: `cowsay` y `htop`

## 📋 Requisitos

- Docker Desktop
- WSL2 con Ubuntu (para Windows)
- Ansible instalado en WSL2

## 🚀 Cómo ejecutar

### 1. Levantar los servidores Docker
```bash
docker-compose up -d --build
```

### 2. Ejecutar Ansible desde WSL2
```bash
cd ~/ansible-practica
ansible all -m ping
ansible-playbook playbooks/setup.yml
```

## 📊 Resultado de la ejecución
```
PLAY RECAP *********************************************************
ubuntu1  : ok=8  changed=5  unreachable=0  failed=0  skipped=0
ubuntu2  : ok=8  changed=5  unreachable=0  failed=0  skipped=0
ubuntu3  : ok=8  changed=5  unreachable=0  failed=0  skipped=0
ubuntu4  : ok=8  changed=5  unreachable=0  failed=0  skipped=0
ubuntu5  : ok=8  changed=5  unreachable=0  failed=0  skipped=0
```

## 👨‍💻 Autor

George S S R - ITLA
