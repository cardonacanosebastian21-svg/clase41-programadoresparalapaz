# Procedimiento de despliegue y operación básica

Guía paso a paso para instalar, configurar, ejecutar y verificar la aplicación Node.js de la Semana 9. Está pensada para estudiantes que recién empiezan con despliegue local.

---

## 1. Objetivo

Al terminar este procedimiento podrás:

- Instalar las dependencias del proyecto.
- Configurar variables de entorno de forma segura.
- Ejecutar la aplicación con Node.js y con PM2.
- Comprobar que las rutas responden correctamente.
- Evitar subir archivos sensibles al repositorio.

---

## 2. Entorno de trabajo

| Herramienta | Para qué se usa |
|-------------|-----------------|
| GitHub Codespaces | Entorno de desarrollo en la nube |
| Node.js | Ejecutar JavaScript en el servidor |
| npm | Instalar paquetes y ejecutar scripts |
| Express | Framework web de la aplicación |
| dotenv | Leer variables desde el archivo `.env` |
| PM2 | Mantener la app en ejecución y ver logs |
| Git | Control de versiones |

---

## 3. Requisitos previos

Antes de continuar, confirma lo siguiente:

1. Tienes acceso al repositorio del curso.
2. Abriste el proyecto en **GitHub Codespaces** (o en tu entorno local equivalente).
3. Estás dentro de la carpeta del proyecto:

```bash
cd semana9-app-comunitaria
```

4. Node.js y npm están disponibles. Puedes comprobarlo con:

```bash
node --version
npm --version
```

5. Creaste el archivo `.env` **solo en tu máquina o Codespace**. Ese archivo no debe subirse a GitHub.

---

## 4. Configurar variables de entorno

La aplicación lee la configuración desde un archivo llamado `.env` en la raíz de `semana9-app-comunitaria`.

### 4.1 Crear el archivo

Crea el archivo `.env` con esta estructura (usa valores de práctica, no secretos reales):

```env
PORT=3000
APP_NAME=App Comunitaria Semana 9
APP_ENV=development
REQUIRE_TELEGRAM=true
TELEGRAM_BOT_TOKEN=TOKEN_DE_PRACTICA_NO_REAL
```

### 4.2 Qué significa cada variable

| Variable | Descripción |
|----------|-------------|
| `PORT` | Puerto donde escucha la aplicación (por ejemplo, `3000`) |
| `APP_NAME` | Nombre visible de la app |
| `APP_ENV` | Entorno de ejecución (`development` en prácticas) |
| `REQUIRE_TELEGRAM` | Indica si la app exige configuración de Telegram |
| `TELEGRAM_BOT_TOKEN` | Token de práctica; **nunca uses uno real en repos públicos** |

> **Importante:** No subas `.env` al repositorio. No compartas tokens en chats, capturas de pantalla ni con herramientas de IA.

---

## 5. Instalar dependencias

Desde la carpeta `semana9-app-comunitaria`, ejecuta:

```bash
npm install
```

Esto descarga los paquetes listados en `package.json` (Express, dotenv, PM2, etc.).

### Si creas el proyecto desde cero

Solo aplica si aún no existe `package.json` con las dependencias:

```bash
npm install express dotenv
npm install pm2 --save-dev
```

---

## 6. Ejecutar con Node.js (modo simple)

Este modo sirve para probar rápido que la app arranca.

### 6.1 Iniciar la aplicación

```bash
npm start
```

Deberías ver que el servidor queda en escucha en el puerto definido en `.env`.

### 6.2 Verificar en otra terminal

Abre una **segunda terminal**, entra de nuevo a `semana9-app-comunitaria` y ejecuta:

```bash
curl http://localhost:3005/estado
```



**Resultado esperado:** una respuesta JSON que confirma que la app está activa.

Para detener el servidor en la primera terminal, presiona `Ctrl + C`.

---

## 7. Ejecutar con PM2 (modo operación)

PM2 mantiene la aplicación corriendo en segundo plano y facilita reinicios y logs. Es útil para simular un entorno más parecido a producción.

Todos los comandos se ejecutan desde `semana9-app-comunitaria`.

### 7.1 Iniciar

```bash
npx pm2 start server.js --name app-semana9
```

### 7.2 Ver procesos activos

```bash
npx pm2 list
```

Debes ver `app-semana9` con estado **online**.

### 7.3 Reiniciar

```bash
npx pm2 restart app-semana9
```

### 7.4 Detener

```bash
npx pm2 stop app-semana9
```

### 7.5 Revisar logs (últimas 20 líneas)

```bash
npx pm2 logs app-semana9 --lines 20
```

### 7.6 Eliminar el proceso al terminar la práctica

```bash
npx pm2 delete app-semana9
```

> **Alternativa:** el proyecto también incluye scripts npm (`npm run pm2:start`, `npm run pm2:list`, etc.) que ejecutan los mismos comandos de PM2.

---

## 8. Rutas para verificar

Prueba estas URLs en el navegador o con `curl` (ajusta el puerto si es necesario):

| Ruta | Qué comprueba |
|------|----------------|
| `/` | Página o respuesta principal |
| `/saludo` | Ruta de saludo |
| `/estado` | Estado general del servicio |
| `/api/info` | Información básica de la API |
| `/diagnostico` | Diagnóstico de configuración |

Ejemplo:

```bash
curl http://localhost:3000/estado
curl http://localhost:3000/diagnostico
```

---

## 9. Archivos que no deben subirse a Git

El `.gitignore` del proyecto ya excluye estos elementos. No los fuerces con `git add -f`:

| Archivo o carpeta | Motivo |
|-------------------|--------|
| `.env` y `*.env` | Contienen configuración y secretos locales |
| `node_modules/` | Dependencias; se regeneran con `npm install` |
| `uploads/*` | Archivos de prueba subidos por usuarios |
| `logs/*` | Registros locales de la aplicación |
| `tmp/*` | Archivos temporales |

Las carpetas vacías (`uploads/`, `logs/`, `tmp/`) se conservan en el repo gracias a archivos `.gitkeep`.

---

## 10. Verificación de seguridad antes del commit

Antes de hacer commit, confirma que Git **ignora** los archivos sensibles:

```bash
git status
git check-ignore -v .env
git check-ignore -v uploads/documento-prueba.txt
git check-ignore -v logs/app.log
git check-ignore -v tmp/temporal.txt
```

**Qué buscar:**

- `git status` no debe listar `.env`, `node_modules/` ni logs locales.
- `git check-ignore -v` debe mostrar una regla del `.gitignore` para cada ruta probada.

---

## 11. Registrar cambios en Git

Cuando hayas verificado que no hay archivos sensibles en el área de staging:

```bash
git add .
git commit -m "Clase 44 documenta despliegue y protege archivos locales"
git push -u origin clase-44-documentacion-ia-gitignore
```

> Sustituye el nombre de la rama (`clase-44-documentacion-ia-gitignore`) por la rama de trabajo que indique tu docente, si es distinta.

---

## 12. Advertencias finales

- No publiques tokens ni contraseñas en el código, commits o issues.
- No subas el archivo `.env` al repositorio.
- No subas logs locales ni archivos que hayan sido cargados en pruebas.
- No pegues credenciales en herramientas de IA ni en capturas de pantalla.
- Lee cada comando antes de ejecutarlo; si algo no coincide con tu entorno, pregunta antes de continuar.

---

## Resumen rápido

```bash
cd semana9-app-comunitaria
npm install
npm start                                    # prueba rápida
curl http://localhost:3000/estado            # verificación
npx pm2 start server.js --name app-semana9   # modo operación
npx pm2 list
git status
git check-ignore -v .env
```
