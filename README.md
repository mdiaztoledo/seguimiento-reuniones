# Seguimiento de reuniones

Aplicación web de **un solo archivo HTML** para llevar el hilo de las reuniones que se repiten (comités, seguimientos semanales, reuniones con un cliente): temas, acuerdos, siguientes pasos con responsable y fecha, notas, actas y resúmenes.

- Sin instalación, sin cuenta, sin servidor y **sin conexión a internet**.
- Sin dependencias: HTML, CSS y JavaScript puros dentro del propio archivo.
- Los datos se quedan en tu navegador (`localStorage`) y se pueden vincular a un archivo JSON en disco, exportar e importar.

Versión actual: **11.1** (se muestra en la cabecera de la aplicación y al final de la pestaña «Ayuda»). Consulta el [CHANGELOG](CHANGELOG.md).

## Cómo usarla

1. Descarga [`seguimiento_reuniones.html`](seguimiento_reuniones.html) (botón «Download raw file» en GitHub, o clona el repositorio).
2. Ábrelo con Chrome, Edge o Brave (se recomienda; en otros navegadores funciona, pero sin vincular archivo en disco).
3. Crea tus temas con «Nuevo tema» (tecla `N`) y pulsa «Iniciar reunión» cuando empiece la reunión.

El archivo se llama siempre `seguimiento_reuniones.html`; **la versión no va en el nombre, sino dentro de la aplicación**.

## Qué incluye

| Vista | Para qué sirve |
|---|---|
| **Temas** | Lista de asuntos con acuerdos, siguientes pasos (responsable, fecha, estado) y notas en Markdown ligero. Archivar, mover entre espacios, eliminar, navegar al anterior/siguiente. |
| **Radar** | Todos los pasos y acuerdos abiertos de un vistazo, con los vencidos y los que vencen pronto. |
| **Reuniones** | Calendario y reuniones activas o cerradas; lo que anotes con una reunión activa queda asociado a ella. |
| **Histórico** | Registro de todos los cambios, filtrable. |
| **Acta / Resumen** | Genera el acta y un resumen para enviar por correo. |
| **Ayuda** | Guía de uso dentro de la propia aplicación. |

Además: varios espacios (una serie de reuniones por espacio), modo presentación, tema claro/oscuro y cinco aspectos visuales (Discreto, Equilibrado, Intenso, Carbon y Petróleo), exportación e importación JSON y Bandeja IA para volcar transcripciones.

## Tus datos

- Se guardan en el `localStorage` del navegador, **por origen**: abrir el archivo desde otra ruta o carpeta puede mostrar datos distintos. Para no depender de eso, vincula un archivo en disco desde el menú de datos.
- Nada se envía a ningún servidor.
- Haz copias con la exportación JSON, sobre todo antes de importar, compactar o eliminar.

## Estructura del repositorio

```
seguimiento_reuniones.html   La aplicación (el único archivo que necesitas)
README.md                    Este documento
CHANGELOG.md                 Historial de versiones
LICENSE                      Licencia MIT
.gitignore / .gitattributes  Configuración de Git
```

## Publicar una versión nueva

1. Edita `seguimiento_reuniones.html`.
2. Sube el número en tres sitios: la constante `APP_VERSION`, el `<title>` y la cabecera de este README.
3. Añade una entrada en `CHANGELOG.md`.
4. Haz commit y, si quieres, crea una etiqueta (`git tag v11.1`).

## Licencia

[MIT](LICENSE): puedes usar, copiar, modificar y redistribuir la aplicación conservando el aviso de copyright.

La tipografía IBM Plex (Sans, pesos 300, 400 y 600) va incrustada en el HTML y se distribuye bajo la SIL Open Font License 1.1; su texto y aviso están en [FUENTES-LICENCIA.txt](FUENTES-LICENCIA.txt).
