# Sitio web Grupo de Transporte (grupodetransporte.cl)

Versión corregida el 11 de diciembre de 2026.

## Qué cambió

- **Formularios que sí llegan.** "Cotiza aquí" y "Postula como chofer" ahora envían los datos a **grupodetransportespa@gmail.com** usando FormSubmit (gratis, sin cuenta). Si falla el envío, el visitante ve un mensaje con el WhatsApp.
- **Instagram** agregado en el menú del celular, en Contacto y en el pie de página.
- **Nueva sección "Nuestra flota"** con la Peugeot Partner y la Peugeot Rifter 2025 (por ahora con un ícono; cuando haya fotos se pueden poner).
- **Servicio nuevo: Transporte general.**
- **Cobertura:** ahora dice "toda la Región Metropolitana", con Las Condes como base.
- **Correo visible:** se muestra el Gmail, porque contacto@grupodetransporte.cl todavía no recibe correos.
- **Celular:** el encabezado empujaba el botón del menú fuera de la pantalla y la página se movía hacia el lado. Arreglado.
- **Imágenes:** las de Cyber Day pasaron de 3,8 MB a 450 KB en total (ahora son `.jpg`). Los logos también se achicaron. El sitio completo pasó de 8,5 MB a 1,1 MB.
- **Google y redes:** descripción para Google, ícono de la pestaña (favicon), `sitemap.xml`, `robots.txt`, imagen para compartir por WhatsApp (`og-image.jpg`) y datos de la empresa para Google.

## Paso obligatorio después de publicar: activar los formularios

1. Abre grupodetransporte.cl y envía una cotización de prueba.
2. Llegará un correo de **FormSubmit** a grupodetransportespa@gmail.com (revisa también Spam o Promociones).
3. Haz clic en **"Activate Form"**. Desde ese momento, todas las cotizaciones y postulaciones llegan a ese Gmail.

Si más adelante quieres que lleguen a otro correo, cambia la línea `const FORM_EMAIL = '...'` dentro de `index.html`.

## Cómo publicarlo (Vercel + GitHub, como está hoy)

El sitio se publica solo cada vez que cambian los archivos en GitHub (repositorio `grupodetransportespa-stack/grupodetransporte`).

1. Descomprime el zip en tu computador.
2. Entra a github.com con la cuenta de GDT y abre el repositorio.
3. Pulsa **Add file → Upload files**.
4. Arrastra **todos los archivos de la carpeta** (no la carpeta, sino lo que tiene adentro).
5. Abajo pulsa **Commit changes**.
6. Espera 1 o 2 minutos y abre grupodetransporte.cl. Si ves la versión antigua, recarga con Ctrl+F5.
7. Opcional: en GitHub puedes borrar `cyber-day-wsp.png` y `cyber-day-avalancha.png`, que ya no se usan.

## Pendientes

- Confirmar cómo se escribe el Instagram. Hoy apunta a instagram.com/**grupodetansporte.cl**.
- Fotos reales de la Partner y la Rifter para la sección Flota.
- Las imágenes del slider dicen "Cyber Day"; conviene cambiarlas por algo que sirva todo el año.
- Cuando funcione contacto@grupodetransporte.cl (Google Workspace), cambiar el correo en `index.html`.
- Dar de alta el sitio en Google Search Console y enviar `https://grupodetransporte.cl/sitemap.xml`.
