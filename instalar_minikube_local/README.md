# 🚀 Instalación de Minikube en tu Laptop

Este proyecto/documento acompaña al video sobre cómo instalar **[Minikube](https://www.youtube.com/watch?v=deP82NjoROU)** en tu portátil para correr Kubernetes de manera local.  

---

## 📋 Requisitos Previos

Antes de empezar, asegúrate de tener instalado:

- [Docker Desktop](https://docs.docker.com/desktop/setup/install/mac-install/)  (En mi caso yo estoy usando MacOs)

- Gestor de paquetes brew, si tienes MacOs y una terminal solo tienes que ejecutar estos comandos:
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
- Si tienes zsh, como es mi caso: 

```bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zshrc
```

---

## 🛠️ Instalación de Minikube

### 🔹 En MacOS

- Con la paquetería brew ya puedes instalar super sencillo minikube:
```bash
brew install minikube
```
- Luego cuando tengas descargado minikube, puedes ejecutar primero un status para observar que no hay ningun cluster todavía y ya luego minikube start para empezar la creación.

```bash
minikube status
minikube start
```
- Ya tienes mágicamente un cluster corriendo en tu local. 
