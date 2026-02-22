# Corrección del Ejercicio: HTML Breakfast

## Calificación: 72/100

## Resumen General

Has realizado un buen esfuerzo en este ejercicio y has demostrado comprensión de las etiquetas HTML básicas. Has completado varias de las iteraciones propuestas y además has añadido estilos CSS como bonus, lo cual es muy positivo. Sin embargo, hay varios aspectos que debes mejorar para consolidar tus conocimientos sobre etiquetas HTML y buenas prácticas de desarrollo.

## Análisis por Iteraciones

### Iteración 2: Etiquetas de `<head>` (10/10)

Has implementado correctamente todas las etiquetas requeridas:
- Idioma de la página en inglés con `lang="en"`
- Codificación UTF-8 con `<meta charset="UTF-8">`
- Título de la página "Urban toast"
- Además, has añadido el viewport, que aunque no estaba en los requisitos, es una excelente práctica para diseño responsivo

### Iteración 3: Etiquetas de `<body>` (6/10)

**Lo que has hecho bien:**
- Has creado una barra de navegación con los enlaces solicitados
- Has incluido el título principal (aunque con un error de ortografía)
- Has añadido el párrafo descriptivo
- Has incluido la imagen y el párrafo del pie

**Aspectos a mejorar:**

1. **Error de ortografía**: Has escrito "breaksfast" en lugar de "breakfast" en [index.html](index.html#L36).

2. **Estructura de la navegación**: Has usado una lista `<ul>` dentro del `<header>`, lo cual es correcto. Sin embargo, sería más semántico envolver esta lista en una etiqueta `<nav>`. Piensa en el `<nav>` como la etiqueta que indica "aquí están los enlaces principales de navegación". Ejemplo:
   ```html
   <header>
       <nav>
           <ul class="navegacion">
               <!-- tus enlaces -->
           </ul>
       </nav>
   </header>
   ```

3. **Pie de foto**: Has usado `<figcaption>` para el pie de foto, pero falta envolver tanto la imagen como el figcaption en una etiqueta `<figure>`. El `<figcaption>` solo funciona correctamente dentro de un `<figure>`. Puedes pensar en `<figure>` como un contenedor que agrupa una imagen con su descripción. Además, hay un error en el cierre de la etiqueta `<img>`: tienes un `>` de más después de la URL.

4. **Estructura del footer**: El pie de página debería incluir el enlace "Contact Us" y el texto "From the oven with love", ambos están presentes pero podrías organizar mejor el contenido usando párrafos o elementos semánticos como `<p>` para cada uno.

### Iteración 4: Párrafos (5/10)

Has incluido el texto sobre el restaurante en [aboutus.html](aboutus.html#L35-L43), pero hay varios problemas:

1. **Duplicación del contenido**: Has incluido el mismo párrafo dos veces en la página. La primera vez sin resaltar las palabras requeridas y la segunda vez con un intento de resaltarlas.

2. **Etiqueta incorrecta para resaltar**: Has utilizado `<span>` para resaltar "quality ingredients", pero el ejercicio pide usar la etiqueta de "texto importante". En HTML, cuando queremos marcar algo como importante, usamos la etiqueta `<strong>`. El `<span>` es solo para aplicar estilos, pero no indica importancia semántica. Piensa en `<strong>` como subrayar algo importante en un libro de texto.

3. **Recomendación**: Elimina el párrafo duplicado y deja solo uno con la etiqueta correcta:
   ```html
   <p>Our commitment is to use impeccable sourcing and <strong>quality ingredients</strong> to help you code...</p>
   ```

### Iteración 5: Citas (3/10)

Has intentado crear una cita usando la etiqueta `<cite>` en [aboutus.html](aboutus.html#L56-L58), pero esta no es la etiqueta correcta para este propósito.

**Diferencia entre `<cite>` y `<blockquote>`:**
- `<cite>`: Se usa para referenciar el título de una obra (un libro, una película, una canción)
- `<blockquote>`: Se usa para citas textuales en bloque, que es lo que necesitas aquí

Para la frase "Good code & good coffee, everyday", deberías usar:
```html
<blockquote>
    <p>Good code & good coffee, everyday</p>
</blockquote>
```

### Iteración 6: Listas (6/10)

Has creado listas en [menu.html](menu.html#L33-L69), lo cual es correcto. Sin embargo, hay algunos problemas:

1. **Estructura de listas anidadas**: Has creado listas dentro de listas (sublistas dentro de `<li>`), lo cual es válido, pero no era necesario según el ejercicio. El ejercicio pedía dos listas simples: una de cafés y otra de tés.

2. **Nombres de productos**: Has incluido tipos de café y té diferentes a los solicitados en el ejercicio. El ejercicio pedía: Café latte, American, Machiatto, Capuccino para cafés y Earl Grey, Green Tea, Rooibos para tés.

3. **Título del menú**: Has incluido un título con `<h1>Menu lista cafe</h1>`, lo cual es correcto.

**Recomendación**: Para este nivel, es mejor seguir exactamente lo que pide el ejercicio antes de añadir variaciones propias.

### Iteración 6 Bonus: Tabla (5/10)

Has creado una tabla en [menu.html](menu.html#L71-L93), lo cual demuestra que conoces la estructura básica de las tablas. Sin embargo, hay errores importantes:

1. **Estructura incorrecta de la tabla**: Has usado `<tbody>` para cada fila de datos, cuando en realidad solo debe haber un `<tbody>` que contenga todas las filas `<tr>`. Cada fila debe estar dentro de un `<tr>` (table row), y cada celda dentro de un `<td>` (table data).

2. **Cierre duplicado de caption**: Tienes un `</caption>` al final de la tabla que no tiene su apertura correspondiente.

**Estructura correcta de una tabla:**
```html
<table>
    <caption>Menu lista cafe</caption>
    <thead>
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Price</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Espresso</td>
            <td>Coffee</td>
            <td>$1.50</td>
        </tr>
        <tr>
            <td>Mocha</td>
            <td>Coffee</td>
            <td>$1.80</td>
        </tr>
    </tbody>
</table>
```

Piensa en una tabla como una hoja de cálculo: `<thead>` son los encabezados de las columnas, `<tbody>` contiene todos los datos, `<tr>` es una fila completa y `<td>` es cada celda individual.

### Iteración 7: Formulario de Reservas (7/10)

Has creado un formulario en [contact.html](contact.html#L33-L58) con varios campos, lo cual está muy bien. Sin embargo, hay algunas diferencias con lo solicitado:

**Lo que has hecho bien:**
- Estructura correcta del formulario con `<form>`
- Uso de `<label>` asociados a los campos con el atributo `for`
- Campos de tipo `text`, `email`, y `select`
- Botón de envío
- Atributo `required` en algunos campos

**Aspectos a mejorar:**

1. **Título del formulario**: El ejercicio pedía el título "Reservas Aquí", pero has puesto "Contact us". Aunque has creado un formulario de contacto válido, no coincide exactamente con lo pedido.

2. **Campos solicitados**: El ejercicio pedía específicamente:
   - Campo para el nombre (lo tienes)
   - Selección entre "Snack or Breakfast" (tienes un select pero con "productos")
   - Selección de número de personas (1 a 4) (tienes un select con "comensales" de 1 a 5, casi correcto)
   - Botón de envío (lo tienes)

3. **Campos adicionales**: Has añadido campos de email y message que no se pedían. Aunque es bueno tomar iniciativa, en ejercicios de aprendizaje es importante seguir primero las especificaciones exactas.

### Iteración 8: Elementos del pie de página (4/10)

Has incluido un enlace "Contact Us" en el footer de todas las páginas, lo cual está bien. Sin embargo:

1. **Enlace de correo**: El ejercicio pedía que el enlace "Contact us" abriera la aplicación de correo del usuario. Para esto, deberías usar un enlace `mailto:`. Por ejemplo:
   ```html
   <a href="mailto:info@urbantoast.com">Contact Us</a>
   ```
   
2. **Horario de apertura**: No has incluido el horario de apertura del restaurante en el pie de página, que era parte de los requisitos de esta iteración.

### Bonus: Vídeo (0/5)

No has implementado esta característica bonus. No es un problema ya que era opcional, pero sería una buena práctica para el futuro explorar la etiqueta `<video>` de HTML5.

### Bonus: CSS (10/10)

Has añadido estilos CSS a tu proyecto, lo cual es excelente y muestra iniciativa. Has demostrado conocimiento de:
- Flexbox para la navegación
- Selectores de clases
- Pseudo-clases como `:hover`
- Propiedades de color, tipografía y espaciado

Este es un gran añadido que mejora la presentación de tu proyecto. Nota que hay un pequeño error en el CSS: en la línea 5 has escrito `opacity: 0,5;` pero en CSS se usa punto decimal, no coma: `opacity: 0.5;`

## Validación W3C

No he podido verificar si has validado tu código con el validador de W3C. Te recomiendo encarecidamente que uses https://validator.w3.org/ para verificar tu HTML. Esto te ayudará a detectar errores que quizás no veas a simple vista.

## Revisión de Commits

Tus mensajes de commit necesitan mejorar significativamente. Analicemos cada uno:

1. **"add"** (aparece dos veces): Este mensaje es extremadamente vago. No dice qué se añadió ni por qué.
2. **"add styles"**: Es mejor, pero aún es muy general. ¿Qué estilos específicamente?
3. **"my-first-website"**: Este mensaje no describe un cambio específico.

### Buenas prácticas para mensajes de commit:

1. **Sé específico y descriptivo**: El mensaje debe explicar QUÉ cambiaste y, si no es obvio, POR QUÉ.

2. **Usa el imperativo**: Escribe como si estuvieras dando una orden: "Add", "Fix", "Update", "Remove".

3. **Primera línea corta pero informativa**: Máximo 50 caracteres, resume el cambio.

4. **Ejemplos de buenos mensajes para tu proyecto:**
   - "Add navigation header to all pages"
   - "Create contact form with name and email fields"
   - "Fix typo in breakfast heading"
   - "Add CSS styles for navigation and footer"
   - "Create menu page with coffee and tea lists"
   - "Add table structure to display menu items"

5. **Estructura recomendada:**
   ```
   Verbo + qué hiciste
   
   [Opcional: Explicación más detallada si es necesario]
   ```

6. **Haz commits pequeños y frecuentes**: En lugar de hacer un gran commit con muchos cambios, haz commits cada vez que completes una funcionalidad pequeña. Por ejemplo:
   - Un commit para crear la estructura HTML básica
   - Otro commit para añadir la navegación
   - Otro para cada página nueva
   - Uno para los estilos CSS

### Ejercicio para mejorar:

Intenta reescribir mentalmente tus commits anteriores con mensajes más descriptivos:
- En lugar de "add", podrías haber escrito: "Add basic HTML structure and navigation"
- En lugar de "add styles", podrías haber escrito: "Add CSS styling for navigation and layout"

## Recomendaciones Generales

1. **Lee cuidadosamente las instrucciones**: Antes de empezar a codificar, lee todas las iteraciones y haz una lista de lo que necesitas hacer. Esto te ayudará a no olvidar requisitos.

2. **Revisa la ortografía**: Pequeños errores como "breaksfast" en lugar de "breakfast" pueden parecer menores, pero en el desarrollo web profesional, estos detalles importan.

3. **Aprende la diferencia entre etiquetas semánticas**: 
   - `<strong>` vs `<span>` para resaltar
   - `<blockquote>` vs `<cite>` para citas
   - `<figure>` + `<figcaption>` para imágenes con descripción

4. **Estructura de tablas**: Practica más con las tablas. Recuerda: un `<thead>`, un `<tbody>`, y dentro de cada uno, filas (`<tr>`) que contienen celdas (`<th>` o `<td>`).

5. **Comenta tu código**: Aunque no era un requisito, añadir comentarios en HTML te ayudará a ti y a otros a entender la estructura:
   ```html
   <!-- Navigation section -->
   <nav>
       <!-- Navigation links -->
   </nav>
   ```

6. **Consistencia**: Mantén un estilo consistente en todo tu código (indentación, espaciado, nombres de archivos).

## Puntos Fuertes

1. Has completado la mayoría de las iteraciones del ejercicio
2. Has añadido CSS y demostrado conocimiento de Flexbox y estilos básicos
3. Has usado el atributo `required` en los formularios, mostrando atención al detalle
4. Tu estructura general de HTML es correcta con doctype, html, head y body
5. Has creado múltiples páginas y las has vinculado correctamente (con pequeñas inconsistencias en los nombres)

## Áreas de Mejora Prioritarias

1. **Semántica HTML**: Aprende cuándo usar cada etiqueta según su significado, no solo su apariencia
2. **Atención al detalle**: Revisa los requisitos y verifica que has incluido todo lo solicitado
3. **Estructura de elementos complejos**: Practica especialmente con tablas y elementos anidados como figure
4. **Mensajes de commit**: Implementa inmediatamente las buenas prácticas de commits para tus próximos proyectos
5. **Validación**: Acostúmbrate a validar tu código con herramientas como el validador de W3C

## Conclusión

Has demostrado un buen inicio en el aprendizaje de HTML. Tu esfuerzo es visible y has conseguido crear un sitio web funcional con múltiples páginas. Los errores que has cometido son comunes en esta etapa de aprendizaje y son perfectamente normales.

El siguiente paso es enfocarte en la precisión: seguir exactamente las especificaciones y aprender el propósito semántico de cada etiqueta. No se trata solo de que el código "funcione" visualmente, sino de usar las etiquetas correctas para el propósito correcto.

Sigue practicando, presta atención a los detalles y lee documentación de MDN Web Docs cuando tengas dudas sobre qué etiqueta usar. Con práctica regular, estos conceptos se volverán naturales para ti.

Enhorabuena por completar tu primer proyecto web y por tu iniciativa al añadir CSS. Sigue así y continúa mejorando tus habilidades paso a paso.
