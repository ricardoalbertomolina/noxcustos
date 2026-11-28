# noxcustos
Gestor de contraseñas local con cifrado — proyecto de portafolio (NoxCustos)
# NoxCustos

> *Nox* (noche) + *Custos* (guardián): el guardián nocturno de tus contraseñas.

**Gestor de contraseñas local y cifrado — proyecto de portafolio.**

**Aviso**: Este es un proyecto personal con fines educativos y de
portafolio. No ha sido auditado por seguridad. **No lo uses para almacenar
contraseñas reales.**

---

## Contexto

Un cliente ficticio necesita una **aplicación de escritorio para guardar sus
contraseñas de forma local**, sin depender de internet ni de servicios en la
nube, porque no confía en ellos. El flujo es simple: al abrir la aplicación
introduce una **contraseña maestra**; si es correcta, accede a su lista de
contraseñas guardadas.

Cada contraseña almacenada tiene:

- **Nombre** del servicio (p. ej. "Gmail", "Banco")
- **Usuario**
- **Contraseña**
- **Nota** (opcional)
- **Categoría** (opcional: "Trabajo", "Personal", "Redes")

El cliente quiere poder **agregar, editar, borrar y buscar** contraseñas,
**generar contraseñas aleatorias fuertes** con un botón, y **exportar todo a
un archivo** como backup. Las contraseñas deben estar **cifradas en la base
de datos**, nunca en texto plano. Y si olvida la maestra, **no debe existir
forma de recuperarla**: es una decisión consciente del usuario, no un fallo
del programa.

---

## El problema

### Desde el punto de vista del usuario

Hoy una persona promedio tiene decenas de cuentas (correo, bancos, redes,
trabajo). La práctica recomendada es usar una contraseña distinta y robusta
para cada una, pero memorizarlas es imposible. Las alternativas habituales
tienen problemas:

- **Reutilizar la misma contraseña** → si una filtración compromete una
  cuenta, compromete todas.
- **Anotarlas en papel o en un archivo de texto** → quedan expuestas a
  cualquiera que acceda al dispositivo.
- **Usar gestores en la nube** → requieren confiar en un tercero y depender
  de una conexión.

El cliente ficticio de este proyecto quiere una solución **local**: un
programa en su propia computadora que guarde sus contraseñas de forma
segura, sin enviar nada a internet.

### Desde el punto de vista técnico

El reto no es "guardar contraseñas en un archivo", sino hacerlo de modo que:

1. Sin la contraseña maestra, los datos sean **inútiles** para cualquiera
   que acceda al archivo (ni el propio programa puede leerlos).
2. La maestra **no se almacene** en ningún lado, ni siquiera como hash
   reversible.
3. Perder la maestra signifique perder el acceso **por diseño**, no por un
   descuido de implementación.

### Lo que este proyecto NO resuelve (alcance)

- No protege contra malware o keyloggers en el dispositivo del usuario.
- No sincroniza entre dispositivos (es local por definición).
- No ha sido auditado por seguridad; es un proyecto educativo.

Reconocer los límites del proyecto es parte del diseño, no una debilidad.

---

## Requisitos funcionales

- **RF1 — Crear contraseña maestra**: la primera vez que se abre la app, el
  usuario define su maestra.
- **RF2 — Maestra irrecuperable**: si se pierde, no hay acceso a los datos.
  No se almacena ni se puede reconstruir.
- **RF3 — Desbloquear**: con la maestra correcta, el usuario accede a su
  lista de contraseñas.
- **RF4 — Agregar entrada**: nombre, usuario, contraseña, nota (opcional),
  categoría (opcional).
- **RF5 — Ver lista**: mostrar las entradas almacenadas.
- **RF6 — Editar entrada**: modificar cualquier campo de una entrada.
- **RF7 — Borrar entrada**: eliminar una entrada con confirmación.
- **RF8 — Buscar**: filtrar entradas por nombre, usuario o categoría.
- **RF9 — Generar contraseña aleatoria fuerte** con un botón.
- **RF10 — Exportar backup cifrado**: volcar todas las entradas a un archivo
  cifrado, restaurable solo con la maestra correcta.

---

##  Requisitos no funcionales

- **RNF1 — Cifrado en reposo**: **todas** las entradas (nombre, usuario,
  contraseña, nota y categoría) se guardan cifradas en la base de datos.
  Nada queda legible en disco, ni siquiera los nombres de los servicios.
- **RNF2 — Local y offline**: sin conexión a internet ni servicios externos.
- **RNF3 — Escritorio**: aplicación nativa de escritorio (Python + Tkinter).
- **RNF4 — Persistencia**: SQLite como base de datos local.
- **RNF5 — Backup cifrado**: el usuario puede exportar sus datos a un archivo
  cifrado; no existe exportación en texto plano.

---



El programa se organiza en tres capas que no se conocen entre sí directamente:
