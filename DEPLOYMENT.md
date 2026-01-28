# 🚀 Guía para Publicar tu CV en GitHub Pages

## ✅ Progreso Actual
- ✅ Git inicializado
- ✅ Archivos agregados
- ✅ Primer commit realizado

## 📋 Pasos para Publicar (Opción 1: GitHub CLI - MÁS FÁCIL)

### 1. Instalar GitHub CLI (si no lo tienes)
Descarga desde: https://cli.github.com/
O ejecuta en PowerShell:
```powershell
winget install --id GitHub.cli
```

### 2. Autenticarte con GitHub
```bash
gh auth login
```
- Selecciona: GitHub.com
- Protocolo: HTTPS
- Autenticar con: Login with a web browser
- Copia el código y pégalo en el navegador

### 3. Crear el repositorio y publicar
```bash
# Crear repositorio público
gh repo create cv-juan-manuel --public --source=. --remote=origin --push

# Habilitar GitHub Pages
gh repo edit --enable-pages --pages-branch=master
```

### 4. ¡Listo! Tu CV estará en:
```
https://[tu-usuario-github].github.io/cv-juan-manuel
```

---

## 📋 Pasos para Publicar (Opción 2: Interfaz Web de GitHub)

### 1. Crear cuenta en GitHub
Si no tienes cuenta: https://github.com/join

### 2. Crear nuevo repositorio
1. Ve a: https://github.com/new
2. Nombre del repositorio: `cv-juan-manuel` (o el que prefieras)
3. Descripción: "CV Profesional de Juan Manuel Rubio Gallego"
4. Selecciona: **Public** (público)
5. **NO** marques "Initialize this repository with a README"
6. Click en "Create repository"

### 3. Conectar tu carpeta local con GitHub
GitHub te mostrará instrucciones. Copia y ejecuta estos comandos en PowerShell:

```bash
# Cambiar la rama a 'main' (GitHub usa 'main' por defecto ahora)
git branch -M main

# Conectar con tu repositorio (REEMPLAZA 'tu-usuario' con tu usuario de GitHub)
git remote add origin https://github.com/tu-usuario/cv-juan-manuel.git

# Subir los archivos
git push -u origin main
```

### 4. Activar GitHub Pages
1. Ve a tu repositorio: `https://github.com/tu-usuario/cv-juan-manuel`
2. Click en "Settings" (Configuración)
3. En el menú lateral, click en "Pages"
4. En "Source" (Fuente):
   - Branch: `main`
   - Folder: `/ (root)`
5. Click en "Save"

### 5. ¡Listo! Espera 1-2 minutos
Tu CV estará disponible en:
```
https://tu-usuario.github.io/cv-juan-manuel
```

---

## 🎯 OPCIÓN 3: Netlify (Aún más fácil - RECOMENDADA SI NO USAS GITHUB)

### Netlify Drop (Sin cuenta, arrastra y suelta)
1. Ve a: https://app.netlify.com/drop
2. Arrastra la carpeta completa del proyecto
3. ¡Listo! Te dará una URL automática

### Netlify con cuenta (Mejor opción - URL personalizada)
1. Ve a: https://app.netlify.com/signup
2. Regístrate con email o GitHub
3. Click en "Add new site" → "Deploy manually"
4. Arrastra la carpeta del proyecto
5. En "Site settings" → "Change site name"
6. Elige un nombre: `juan-manuel-cv` 
7. Tu CV estará en: `https://juan-manuel-cv.netlify.app`

---

## 📝 Actualizar el CV en el Futuro

### Si usas GitHub Pages:
```bash
# Después de hacer cambios en los archivos
git add .
git commit -m "Actualización del CV"
git push
```

### Si usas Netlify:
- Opción A: Arrastra nuevamente la carpeta
- Opción B: Conecta con GitHub para despliegue automático

---

## 🌟 Dominio Personalizado (Opcional)

### Para GitHub Pages:
1. Compra un dominio (Namecheap, GoDaddy, etc.)
2. En Settings → Pages → Custom domain
3. Agrega tu dominio: `juanmanuelrubio.com`
4. Configura DNS en tu proveedor

### Para Netlify:
1. En Site settings → Domain management
2. Add custom domain
3. Sigue las instrucciones de DNS

---

## ❓ ¿Cuál elegir?

| Característica | GitHub Pages | Netlify |
|----------------|--------------|---------|
| **Facilidad** | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **Velocidad** | Rápido | Muy rápido |
| **SSL Gratis** | ✅ | ✅ |
| **Dominio propio** | ✅ | ✅ |
| **Deploy** | Git push | Arrastra carpeta |
| **Mejor para** | Si usas Git | Si quieres rapidez |

**Mi recomendación**: 
- **Netlify** si quieres publicar YA (5 minutos)
- **GitHub Pages** si quieres control con Git

---

## 🆘 ¿Necesitas Ayuda?

Dime cuál opción prefieres y te ayudo paso a paso:
1. GitHub CLI (automático)
2. GitHub Pages (interfaz web)
3. Netlify (más fácil)

---

## 📂 Archivos del Proyecto

Ya está todo listo en:
```
C:\Users\juan3\.gemini\antigravity\playground\phantom-orion
```

Archivos incluidos:
- ✅ index.html
- ✅ style.css
- ✅ profile.jpg
- ✅ README.md
- ✅ .gitignore
- ✅ .git/ (repositorio inicializado)
