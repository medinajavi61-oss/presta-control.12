# 💰 PrestaControl — Control de Préstamos

Aplicación **portable e installable** en **Android, iPhone y Windows** para llevar el control de un negocio de préstamos de dinero.

## ✅ Qué hace

- **Clientes**: nombre, teléfono, cédula, dirección y notas.
- **Préstamos**: monto, % de interés, fecha y fecha de vencimiento.
- **Abonos**: registra cada pago parcial o total de cada préstamo.
- **Resumen general**: cuánto has prestado, cuánto has recuperado, cuánto hay por cobrar.
- **Morosos**: detecta automáticamente los préstamos vencidos y no pagados.
- **Historial por cliente**: todos sus préstamos y todos sus pagos, con fechas y montos.
- **Respaldo**: exporta / importa todos los datos en un archivo JSON.
- **Funciona sin internet**: los datos se guardan en el propio dispositivo.

## 📲 Cómo instalar

La app es un archivo `index.html` (PWA). Tienes dos formas de usarla:

### Opción A — Instalada como aplicación (recomendado)

Necesita estar alojada en internet (por ejemplo **GitHub Pages**, gratis):

1. Sube esta carpeta a un repositorio de GitHub.
2. En el repo: **Settings → Pages → Source: `main` → Save**.
3. Abre la URL `https://TU-USUARIO.github.io/REPO/` en el dispositivo:
   - **Android (Chrome):** menú ⋮ → *Añadir a pantalla de inicio* / *Instalar aplicación*.
   - **iPhone (Safari):** botón Compartir ⬆️ → *Añadir a pantalla de inicio*.
   - **Windows (Edge/Chrome):** icono ⊕ en la barra de direcciones → *Instalar*.

Se instala con su propio icono y funciona offline.

### Opción B — Directo sin instalar

Copia `index.html` al celular o PC (WhatsApp, cable USB, correo) y ábrelo con el navegador. Todo funciona igual; solo cambia que los datos quedan en ese dispositivo.

## 🗂 Archivos

| Archivo | Propósito |
|---|---|
| `index.html` | La aplicación completa (interfaz + lógica) |
| `manifest.json` | Hace que sea installable como app |
| `sw.js` | Service worker: funciona sin internet |
| `icon-192.png` / `icon-512.png` | Iconos de la aplicación |

## ⚠️ Importante

- Los datos se guardan **en el dispositivo** (localStorage). Si borras los datos del navegador, se pierden: usa **Ajustes → Exportar respaldo** con frecuencia.
- Para usarla en varios dispositivos, exporta el respaldo en uno e impórtalo en el otro.
