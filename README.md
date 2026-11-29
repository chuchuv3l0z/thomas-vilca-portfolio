# Thomas Vilca — tarjeta profesional

Sitio estático Mobile First. No requiere Node, dependencias ni backend.

## Vista previa local
Descomprime el ZIP. Abre `index.html` en el navegador, o ejecuta `python -m http.server 8000` desde esta carpeta y visita http://localhost:8000.

## Publicar y obtener el QR
1. Revisa la información y el PDF, que será accesible públicamente. El CV original tiene una discrepancia estudiante/egresado; la web emplea una expresión neutral. El PDF no se modificó.
2. Sube el contenido de esta carpeta a un repositorio GitHub de tu propiedad. En Vercel importa el repositorio; selecciona framework Other, sin comando de build, y utiliza la raíz como salida. Alternativamente, publica con GitHub Pages desde la rama principal.
3. Abre la URL pública en el teléfono. En Contacto selecciona Ver tarjeta QR; la página genera el QR de la URL pública automáticamente o permite escribirla a mano.
4. Descarga la tarjeta PNG para proyectar, o el QR PNG/SVG. Escanea con otro celular y verifica todos los enlaces. No se incluye un QR ficticio.

## Archivos
- index.html: portafolio y tarjeta digital.
- style.css / script.js: diseño, animaciones y acciones.
- qr.html / qr-page.js / qr-lib.js: generador local de QR (biblioteca MIT de Kazuhiko Arase, adaptada de qrcode-terminal; aviso incluido en el código).
- assets: retrato original, CV original, monograma SVG, contacto vCard.

Los gráficos de proyectos son piezas tipográficas conceptuales, no capturas de los productos. Los proyectos sin enlace público confirmado muestran solamente su descripción. No se publicaron archivos desde este entorno.
