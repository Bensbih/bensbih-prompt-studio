# BENSBIH PROMPT STUDIO - User Manual (es) - v1.5.9

## 1. Que es esta app

- BENSBIH PROMPT STUDIO es un taller para construir y organizar prompts. Funciona sin conexion y sin cuenta.
- El diseno es claro y aireado: cabecera blanca, fondo menta, tarjetas redondeadas con iconos y botones verdes claros.
- El logo: una placa menta con borde esmeralda que lleva las letras BPS del nombre del programa, con una chispa lima. Aparece en la cabecera y como icono de la app.
- Todos tus datos (prompts, roles, comandos, pruebas) se guardan solo en tu navegador y nunca se envian a ningun servidor. Unica excepcion, opcional: las estadisticas anonimas y la opinion que decides enviar, sin texto de prompts.
- El archivo html unico lo lleva todo dentro. Tus datos estan ligados a su ubicacion y nombre: no lo muevas ni renombres tras el primer uso.
- Exporta una copia de seguridad con regularidad desde la pantalla Datos. Es tu unica garantia.

## 2. El Estudio

- Tres modos: auto (la app lo escribe todo desde tu descripcion), asistido (sugiere y tu editas), manual (rellenas todo tu).
- Escribe lo que quieres en el campo de descripcion. Las categorias se detectan solas.
- Elige roles y comandos sugeridos pulsandolos, o activa "mostrar todas las herramientas".
- Insercion de comandos: simbolo tal cual, simbolo con explicacion o instruccion en lenguaje natural. Tu eleccion se guarda.
- Materiales de apoyo: pega texto o adjunta un archivo de texto pequeno (txt/md/json/csv hasta 200 KB) para anadirlo a CONTEXT. Los binarios se rechazan.
- Pulsa "Generar prompt", luego "Copiar todo" o "Guardar". "Analizar" da una puntuacion de calidad sobre 100 con lo que falta.
- La barra "Copiar prompt y abrir plataforma" copia el prompt y abre el sitio para que lo pegues tu mismo.

Examples:
- Ejemplo: escribe "Redacta un video anuncio corto para un perfume de hombre" y pulsa Generar. Esperado: un prompt listo en 4 secciones (ROLE/TASK/CONTEXT/OUTPUT).
- Ejemplo: cambia la insercion a "instruccion en lenguaje natural" con /CONCISE. Esperado: el prompt muestra "manten la respuesta corta..." en vez del simbolo.
- Ejemplo de variables: "{{nombre}} es experto en marketing. Escribe un plan para {{producto}}" con nombre=Khalid, producto=miel. Esperado: una copia rellenada.
- Ejemplo de analisis: pega "escribeme a test@example.com o 0612345678". Esperado: aviso de email y telefono antes de compartir.
- Ejemplo de comparacion: elige dos versiones de un prompt. Esperado: tabla estructural y diff linea a linea, borrados tachados en rojo, anadidos en verde.
- Ejemplo de registro: plataforma=ChatGPT, nota=4, observacion="buen formato arabe". Esperado: la fila aparece y alimenta la media de Informes.

## 3. Biblioteca e importacion

- Todos tus prompts: busqueda, favoritos (estrella), edicion, etiquetas y contadores de uso.
- Al editar un prompt, la version anterior se guarda en "Versiones"; puedes restaurarla o ver el diff coloreado.
- Los borradores (etiqueta starter) son puntos de partida escritos por el asistente; editalos libremente, tus cambios mandan.
- Los prompts del propietario (etiqueta owner) son sus textos originales tal como los envio, con versiones mejoradas solo cuando la mejora es real; los originales nunca se tocan. Sus codigos de comandos (etiqueta owner en la pantalla Comandos) se anadieron tal cual.
- Importacion por lotes: pega texto desde Word o un archivo txt en la tarjeta de importacion, previsualiza e importa la seleccion. Los duplicados se marcan y nada existente se toca.

Examples:
- Ejemplo de importacion: pega "1. Escribe un plan de marketing para un cafe
2. Resume un capitulo en 5 puntos" y pulsa Analizar. Esperado: "Encontrados 2"; selecciona e importa.
- Ejemplo de restauracion: edita un prompt, abre "Versiones", pulsa Restaurar. Esperado: vuelve el texto antiguo y tu edicion queda como version.

## 4. Herramientas

- Variables: detecta variables {{nombre}} y las rellena con tus valores.
- Analisis de sensibilidad: encuentra datos sensibles (emails, telefonos, claves) antes de compartir.
- Mejorar: limpieza conservadora por reglas (sin reformular) con informe de cambios.
- Fusionar: combina varios prompts marcando duplicados y conflictos; los originales no se tocan.
- Comparar: dos prompts dan tabla estructural mas diff linea a linea coloreado; tres o mas dan solo la tabla.
- Dividir y encadenar: divide una tarea compleja en etapas enlazadas con criterios de validacion.
- Registro de pruebas: anota tus resultados en las plataformas (nota 0-5 y observaciones). La app no prueba plataformas por si misma.
- Explicar: por que se sugirio un rol o comando, en dos niveles (principiante/avanzado).

Examples:
- Ejemplo local: pega un prompt largo en Analisis y Comparar con otra version. Esperado: estructura y diff al instante, sin internet.
- Ejemplo externo: copia el borrador de "ingenieria inversa textual" a ChatGPT con un articulo. Esperado (de la plataforma, no de la app): mapa de estructura y plantilla reutilizable.

## 5. Roles

- 43 roles profesionales integrados. Anade, edita, copia o desactiva los tuyos.
- La fusion combina roles relacionados en uno conservando los originales.

Examples:
- Ejemplo: anade el rol "Traductor juridico" con etiqueta translation. Esperado: aparece sugerido cuando la descripcion menciona traduccion legal.

## 6. Comandos

- 76 comandos sugeridos en 24 tipos funcionales. Todos "Sin verificar" hasta que los confirmes en las plataformas.
- Anade, edita, clasifica los tuyos y gestiona alias.
- El boton de importacion acepta el formato: comando — descripcion (uno por linea).
- "Restaurar comandos por defecto" recupera el conjunto original sin borrar tus anadidos.

Examples:
- Ejemplo de importacion: pega "/BREVE — respuestas en 3 lineas" en la importacion de comandos. Esperado: se anade "Sin verificar".
- Ejemplo de verificacion: tras probarlo con exito, cambialo a "Verificado". Esperado: el contador del panel baja.

## 7. Plantillas

- 9 plantillas listas (imagen, traduccion, codigo...). Elige una, rellena sus variables y usa el resultado.
- Puedes guardar cualquier prompt de la biblioteca como plantilla propia.
- Editor de estructura: las 4 secciones base (ROLE/TASK/CONTEXT/OUTPUT) son fijas; puedes anadir y nombrar mas.

Examples:
- Ejemplo: elige la plantilla "Generacion de imagen", subject=coche clasico, style=cinematografico. Esperado: un prompt de imagen completo.

## 8. Colecciones

- Agrupa prompts relacionados en una coleccion (proyecto, cliente, tema).
- Exporta una coleccion como json para compartirla e importa igual.

Examples:
- Ejemplo: crea la coleccion "Proyecto restaurante", anade 3 prompts y exporta. Esperado: un json que tus alumnos importan igual.

## 9. Plataformas

- Un directorio de nombres y enlaces de plataformas de IA. Precios y limites marcados "Sin verificar" porque cambian y no se confirmaron.
- Escribe y guarda tus propias notas por plataforma.

Examples:
- Ejemplo: en ChatGPT guarda la nota "buen arabe, gratis limitado". Esperado: la nota persiste.

## 10. IA con tu propia clave (opcional)

- Desactivado por defecto. Si quieres, guarda tu propia clave API: cifrada en tu dispositivo y nunca en las copias.
- Antes de cualquier envio externo veras un consentimiento explicito y una vista previa de lo que se enviara.
- Sin clave todo funciona en local; la clave solo anade servicios en la nube opcionales.

Examples:
- Ejemplo: guarda una clave API y pide mejorar un prompt. Esperado: pantalla de consentimiento + vista previa exacta antes de enviar; Cancelar lo detiene todo.

## 11. Datos y copias de seguridad

- Exportar copia completa: un archivo json con todos tus datos. La importacion fusiona y nunca sobrescribe (los conflictos se renombran).
- En Chrome/Edge aparecen dos botones opcionales: guardar la copia directamente en un archivo elegido y abrir una desde archivo.
- Copia en Google Drive: construida pero inactiva hasta que crees tu propio ID de cliente de Google (pasos en la guia Drive).
- El panel te recuerda cuando una copia va atrasada.

Examples:
- Ejemplo: pulsa "Exportar copia completa". Esperado: un archivo bps-backup-2026-12-02.json con todos tus datos.
- Ejemplo de fusion: importa el mismo archivo otra vez. Esperado: "0 anadidos, todo existe" y nada cambia.

## 12. Informes

- Estadisticas solo de tus datos locales: prompts, favoritos, borradores, distribucion por idioma y etiqueta, mas usados, estado de verificacion de comandos, resultados de pruebas y actividad reciente.

Examples:
- Ejemplo: tras guardar 45 prompts, 12 en ingles, abre Informes. Esperado: la tarjeta de idiomas muestra en - 12 con su barra.

## 13. Registro de cambios

- Cada cambio de la app queda registrado con id, motivo, estado (hecho/aplazado/esperando), estado de prueba y version.

Examples:
- Ejemplo: busca A-025 en el registro. Esperado: la ficha "Insercion de comandos + materiales" con motivo, estado hecho/probado, version 1.5.0-p3.6.

## 14. Panel

- La pagina inicial: tarjetas de seleccion con iconos que llevan a cada pantalla (Estudio, Biblioteca, Herramientas...) con una descripcion corta y un enlace "Abrir".
- Debajo: numeros rapidos (prompts, roles, comandos sin verificar), ultima copia y prompts recientes.

Examples:
- Ejemplo: cuando toca copia, el panel muestra el recordatorio con los dias desde la ultima.

## 15. Instalacion y actualizaciones

- Desde el archivo unico: funciona al instante sin instalar. Para actualizar, sustituya el archivo por la nueva version.
- Esta app es un solo archivo: "Anadir a pantalla de inicio" solo crea un acceso directo, no una app instalable.

Examples:
- Ejemplo: recibiste BENSBIH_PROMPT_STUDIO.txt. Esperado: renombralo a .html y abrelo en Chrome; funciona sin internet.

## 16. Activacion y licencia

- Prueba: el programa completo es gratis 30 dias desde el primer uso. Despues las herramientas basicas (constructor de prompts y biblioteca) siguen gratis e ilimitadas para siempre, y las avanzadas continuan con limites renovables: asistente IA 5/dia, suite de herramientas 10/dia, ingenieria inversa 5/mes, copia en Drive 2/mes, exportar packs 3/mes.
- Activacion: un codigo del autor elimina todos los limites. El codigo esta vinculado a tu codigo de dispositivo: lo encuentras en Acerca de → Version y activacion con boton de copiar; se lo envias por WhatsApp y el te devuelve tu codigo de activacion.
- Cada copia del programa acepta la activacion directamente: el enlace publicado y el archivo HTML local llevan la clave de verificacion automaticamente desde esta version.
- Reinstalar, borrar los datos del navegador o cambiar de dispositivo cambia tu codigo de dispositivo, asi que necesitas un codigo nuevo del vendedor; tus datos nunca se borran en estos casos.
- Proteccion del reloj: si el reloj del dispositivo retrocede mas de un dia, la activacion se pausa con un mensaje claro; corrige la fecha y la hora y la activacion completa vuelve sola, datos conservados.
- Honestidad: los limites se aplican dentro de la app en tu dispositivo, proteccion ligera y no muro tecnico; la licencia escrita (archivo LICENSE) es la referencia.

Examples:
- Ejemplo: abre Acerca de → Version y activacion, copia tu codigo de dispositivo y envialo al vendedor por WhatsApp. Esperado: te devuelve un codigo vinculado a tu dispositivo; tras introducirlo veras «Version activada. Todas las herramientas sin limites».

## 17. Idiomas

- Interfaz en 4 idiomas (arabe, ingles, frances, espanol) + un borrador en darija pendiente de revision.
- Idioma de interfaz e idioma de prompt son independientes.

Examples:
- Ejemplo: interfaz arabe + idioma de prompt English. Esperado: menus arabes y prompt generado en ingles, sin mezclas.

## 18. Ingenieria inversa (funcion nueva)

- Elige el tipo de material entre 7: imagen, audio, video, sitio/app, archivo zip (solo su lista de archivos), texto/codigo, documento escrito.
- Para cada tipo la app construye un prompt arabe dedicado basado en practicas reales de analistas, editable antes de copiar.
- Cada tipo trae una guia a medida: tipos de plataformas adecuadas, como ejecutar el material alli y limites honestos.
- Copia el prompt y pegalo en la plataforma con el material. «Copiar y abrir» hace ambos pasos; «Enviar al estudio» lo abre en el estudio.
- Honestidad: la app no sube ni analiza ningun archivo por si misma; el analisis ocurre en la plataforma elegida.
- La via de analisis directo en la app (con tu clave API) es una via posterior, solo disenada, inactiva y sin probar con clave real.

Examples:
- Ejemplo: para extraer el prompt de un video de YouTube, abre Ingenieria inversa, elige Video, lee su guia (subtitulos automaticos, archivos SRT/VTT), edita el prompt, copialo y pegalo en la plataforma con el enlace. Esperado: el prompt de generacion (hipotesis documentada) con nivel de confianza y pruebas.

## 19. Conectar la app a internet y a las plataformas de IA (detallado)

- La app nunca se conecta por si misma: sin cuentas, sin rastreo, sin envios automaticos salvo las estadisticas anonimas opcionales que aceptas una vez (desactivadas por defecto, un envio pequeno al dia, sin texto de prompts). La conexion ocurre de 3 formas, todas iniciadas por ti.
- Via 1 (principal, funciona hoy): la barra "Copiar prompt y abrir plataforma" del Estudio. Copia el prompt y abre el sitio en una pestana nueva; tu lo pegas con tu cuenta. Totalmente probada, funciona desde el archivo local.
- Via 2 (opcional): IA con tu propia clave API desde la pantalla AI. La clave se guarda cifrada en tu dispositivo y nunca en las copias. Antes de cualquier peticion ves consentimiento y vista previa exacta. Nota honesta: este camino esta probado solo por SIMULACION (mock) y nunca contra un proveedor real; trata el primer uso real como una primera prueba.
- Via 3 (opcional): copia en Google Drive. Dos pasos fuera de la app: alojarla en un enlace https (la guia cubre GitHub Pages gratis) y crear tu propio ID de cliente Google OAuth para pegarlo en la pantalla Datos. Despues, toca "Conectar cuenta de Google" una vez y aprueba en la ventana emergente; aparecen los botones de copia y restauracion y un boton "Desconectar" que revoca el acceso. Conectar sin ID de cliente abre la tarjeta de configuracion de 5 pasos en lugar de fallar. Nota honesta: el codigo esta construido y probado solo por SIMULACION y nunca hablo con el Google real.
- Resumen: copiar-abrir = probado de verdad. Clave API = probado por simulacion. Drive = probado por simulacion, espera tu ID de cliente.
- Regla general: cada funcion que requiere API tiene una via provisional sin clave, un prompt listo dedicado que copias y ejecutas tu mismo en la plataforma. La pantalla IA los ofrece para mejorar, generar, traducir y deducir; la pantalla Ingenieria inversa para los 7 tipos de material.

Examples:
- Ejemplo copiar-abrir (real, probado): genera un prompt, elige ChatGPT, pulsa "Copiar prompt y abrir plataforma". Esperado: chatgpt.com se abre en otra pestana con el prompt en el portapapeles; pega con Ctrl+V.
- Ejemplo de clave API (solo simulacion): pega tu clave en la pantalla AI y pide mejorar un texto. Esperado: pantalla de consentimiento con el texto exacto, y Cancelar no envia nada. Aun no probado con un proveedor real.
- Ejemplo de Drive (solo simulacion): tras publicar en GitHub Pages y pegar tu ID de cliente, pulsa "Copiar a Drive". Esperado: un archivo de copia en la carpeta oculta de la app. Aun no probado con el Google real.
- Ejemplo sin clave: en la pantalla IA, tarjeta «Sin clave API»: elige Traducir un prompt, copia el prompt listo y pegalo en cualquier plataforma con el prompt, el idioma destino y el nivel. Esperado: la traduccion conservando variables, comandos y numeros.

## 20. Limites honestos y solucion de problemas

- Probado en Chrome y Firefox de escritorio; telefonos reales, Safari y Edge aun no probados.
- Pagina en blanco? Reabre el archivo en Chrome/Edge. Datos perdidos? Asegurate de abrir el mismo archivo en el mismo navegador.
- Restaurar una copia solo fusiona: nunca borra ni reemplaza nada existente.
- La app no ve internet, no convierte archivos ni lee imagenes; cualquier afirmacion contraria es falsa.

Examples:
- Ejemplo: abriste el archivo en otro navegador y tus datos no estaban. Solucion: es normal - viven en el primer navegador; importa tu copia para migrar.

