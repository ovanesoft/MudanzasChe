# 📝 Instrucciones para subir a GitHub

## Opción 1: Crear repo desde GitHub.com (más fácil)

1. **Andá a GitHub.com y logueate**

2. **Ya tenés el repo creado: MudanzasChe** ✅

3. **En tu terminal/consola, navegá a la carpeta del proyecto:**
   ```bash
   cd mudanzas-che
   ```

4. **Conectá tu repo local con GitHub:**
   ```bash
   git remote add origin https://github.com/TU-USUARIO/MudanzasChe.git
   git branch -M main
   git push -u origin main
   ```
   
   Reemplazá `TU-USUARIO` con tu usuario de GitHub.

5. **Listo!** Ya está en GitHub 🎉

---

## 🌐 Activar GitHub Pages (opcional pero recomendado)

Para que la página esté online gratis:

1. En tu repo de GitHub, andá a **Settings**
2. En el menú izquierdo, click en **Pages**
3. En "Branch", seleccioná **main** y la carpeta **/ (root)**
4. Click en **Save**
5. Esperá 1-2 minutos y tu página estará en:
   `https://TU-USUARIO.github.io/MudanzasChe/`

---

## Opción 2: Con GitHub CLI (si tenés instalado)

```bash
cd mudanzas-che
gh repo create MudanzasChe --public --source=. --remote=origin --push
```

---

## 🔄 Para actualizar después

Cuando hagas cambios:

```bash
git add .
git commit -m "Descripción de los cambios"
git push
```

---

## 🚀 Deploy alternativo (sin GitHub Pages)

También podés deployar en:

- **Vercel**: `vercel deploy` (instalá con `npm i -g vercel`)
- **Netlify**: Arrastrá la carpeta en netlify.app/drop
- **Firebase**: `firebase deploy` (instalá Firebase CLI)

---

## 📱 Recordá cambiar el número de WhatsApp!

En `index.html`, buscá:
```html
href="https://wa.me/5491123456789
```

Y cambialo por tu número real (con código de país, sin +, sin espacios).

---

¿Algún problema? Mandame un mensaje 🤙
