# PedalVolt · Landing page (PMV)

Landing page estática del kit PedalVolt: convierte el pedaleo de una bicicleta en energía para el celular.

## Estructura

```
index.html      Página completa (HTML, CSS y JS en línea)
assets/         Imágenes (webp/jpg) y videos (mp4)
fonts/          Geist y Geist Mono en woff2, fonts.css y licencias
vercel.json     Caché de fuentes y recursos
```

## Ver en local

Abre `index.html` o sirve la carpeta, por ejemplo con `npx serve .`.

## Despliegue en Vercel

1. Sube este repositorio a GitHub.
2. En Vercel, elige **Add New → Project** e importa el repositorio.
3. Framework Preset: **Other**. Deja vacíos el comando de build y el directorio de salida.
4. Pulsa **Deploy**.

## Formulario de reserva

Las reservas se guardan en el `localStorage` del navegador. Para recibirlas, coloca la URL de Formspree o de un Apps Script en `FORM_ENDPOINT` dentro de `index.html`.
