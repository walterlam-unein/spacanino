# Mimo · Spa canino

Registro de mascotas y agenda de un puesto de atención. **La aplicación completa está en `index.html`**. Los estilos, el código, las fotografías de ejemplo y la tipografía están integrados. Puedes probarla abriendo ese archivo en un navegador moderno, sin instalar paquetes ni crear cuentas.

## Publicar en GitHub Pages

1. Descomprime el ZIP. Sube **`index.html`** a la raíz del repositorio. El archivo `README.md` es opcional.
2. Si Pages ya publica la raíz de esa rama, basta con confirmar los cambios. Para activarlo por primera vez, entra en **Settings → Pages**. En **Build and deployment**, elige **Deploy from a branch**, luego la rama con el archivo (por ejemplo, `main`) y **/(root)**. Pulsa **Save**.
3. Cuando GitHub muestre la dirección, ábrela y guárdala en favoritos. Para un proyecto suele ser `https://USUARIO.github.io/REPOSITORIO/`.

Usa la misma dirección y el mismo perfil del navegador cada vez. Si hiciste pruebas abriendo el archivo desde tu equipo, puedes trasladar esos registros al sitio publicado con una copia de seguridad.

## Registrar y agendar

- El interruptor **Datos de ejemplo** permite explorar fichas y citas ficticias. Puedes desactivarlo en cualquier momento antes de registrar tu primera mascota. Los ejemplos se ocultan al guardar datos reales y quedan fuera de las copias de seguridad.
- Pulsa **Registrar mascota**. Escribe su nombre, la persona responsable y un teléfono de 7 a 15 dígitos. Puedes añadir raza, sexo, tamaño, fecha de nacimiento, cuidados y una foto JPG, PNG o WebP de hasta 12 MB. La aplicación guarda una miniatura cuadrada.
- En la ficha pulsa **Agendar cita**, selecciona el servicio, la fecha y una hora disponible. Revisa la hora de salida y guarda. También puedes empezar por **Agendar cita** y crear una ficha breve en el mismo paso.
- En **Agenda**, elige un día para consultar sus citas. Los puntos marcan días con citas activas o completadas. **Próximas citas** reúne las confirmadas y pendientes que siguen en curso o comenzarán más adelante. Permite buscar por nombre, responsable, teléfono, raza o servicio.
- Pulsa el estado para confirmar, completar o cancelar. Una cancelación libera el horario y conserva el historial. Abre la cita para reprogramarla, descargar el evento de calendario (`.ics`) o copiar un recordatorio. El mensaje se envía manualmente. Si cambias una cita, actualiza también la copia de tu calendario externo.
- En **Mascotas**, busca a la mascota, abre su ficha y selecciona **Editar ficha**. Eliminar la ficha borra también sus citas, previa confirmación.

## Horarios y servicios

El horario inicial es de 08:00 a 18:00 todos los días, según el reloj del dispositivo. El engranaje abre **Ajustes del spa**, donde puedes cambiar el nombre, los días y las horas de atención. En **Servicios**, puedes crear y editar los tratamientos y su duración. Las citas existentes conservan sus datos originales.

La agenda ofrece inicios cada 15 minutos. Solo muestra turnos en los que cabe el servicio completo. Una cita de 13:15 a 14:15 permite agendar otra a partir de las 14:15. Si el día elegido no tiene espacio, revisa la siguiente fecha disponible que propone el formulario.

## Dónde se guardan los datos

**Esta es una agenda local para el personal del spa.** Cada navegador mantiene sus propios registros. La página no envía las citas del visitante a recepción ni sincroniza disponibilidad entre equipos. Para que varios clientes reserven en una agenda común hace falta un servicio de datos compartido con control de acceso.

- Usa **Copias de seguridad → Descargar copia (.json)** con frecuencia y antes de cambiar de equipo, navegador o dirección.
- Para trasladar la agenda, abre **Copias de seguridad → Restaurar desde archivo** en el destino. Selecciona el JSON, revisa los totales y confirma. La restauración sustituye el contenido actual. Guarda primero una copia del destino si deseas conservarlo.
- El respaldo incluye datos personales y fotos sin cifrar. **No subas copias de seguridad a GitHub.** Guárdalas en una ubicación privada. Evita el modo incógnito y los perfiles compartidos. Borrar los datos del sitio puede eliminar la agenda.
- La aplicación usa IndexedDB, con localStorage como alternativa. Si ambos están bloqueados, muestra un aviso y conserva los cambios únicamente durante la sesión.

## Para desarrollo

En el HTML, busca `function initial()` para localizar los valores predeterminados de un navegador nuevo. Las secciones `estilos`, `agenda`, `datos`, `iconos` y `app` contienen el CSS y el JavaScript sin minificar. La clave de almacenamiento incluye la ruta del proyecto. La tipografía DM Sans y su licencia SIL OFL 1.1 están integradas en el HTML.

Consulta la [guía de publicación de GitHub Pages](https://docs.github.com/es/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) y los [límites de uso](https://docs.github.com/es/pages/getting-started-with-github-pages/github-pages-limits). GitHub restringe el uso de Pages como alojamiento gratuito para operar negocios en línea y facilitar transacciones comerciales. Para un portal comercial de reservas en línea, elige un alojamiento que admita ese uso.
