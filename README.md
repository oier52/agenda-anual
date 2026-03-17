# 📅 Agenda Anual

Una aplicación web de agenda personal, sin dependencias externas. Funciona directamente en el navegador y guarda todos los datos localmente.

## ✨ Funcionalidades

- Calendario anual con vista mensual
- Escribe notas libres para cada día
- Lista de tareas con checkboxes por día
- Registro de estado de ánimo
- Modo oscuro / claro
- Los datos se guardan automáticamente en el navegador (localStorage)

## 🚀 Cómo usar

### Ver en local
Abre el archivo `index.html` directamente en tu navegador. No necesita servidor.

### Publicar en GitHub Pages

1. Sube este repositorio a GitHub
2. Ve a **Settings → Pages**
3. En *Source* selecciona **Deploy from a branch**
4. Elige la rama `main` y carpeta `/ (root)`
5. Guarda — en 1-2 minutos estará publicado en:

```
https://TU-USUARIO.github.io/agenda-anual
```

## 📁 Estructura

```
agenda-anual/
└── index.html   ← toda la aplicación en un solo archivo
└── README.md
```

## 💾 Datos

Todos los datos se guardan en `localStorage` del navegador. No se envía nada a ningún servidor. Si borras los datos del navegador, se borrarán también las notas.
