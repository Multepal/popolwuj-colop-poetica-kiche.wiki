Welcome to the Wiki of Sam Colop's Poetic K'iche' Edition of the _Popol Wuj_!

**Encoding Conventions and Guidelines**
1. Parts
2. Sections
3. Individual lines

**1. Parts**

Colop divides the text into five parts. These parts are numbered and named in K'iche', with the following order:
1. Nab'e
2. Ukab'
3. Rox
4. Ukaj
5. Ro'

These parts are encoded at minimum using the following element and attributes: `<div type="part">`. This element is the largest division of the text. For easier future processing, these parts will also have an @n attribute corresponding to their order.

Immediately after this element, the name of the part will be encoded in a `<head>` element. For instance:

```
<div type="part" n="1">
    <head>NAB'E</head>
```



Bienvenidxs al Wiki de la versión poética K’iche’ del _Popol Wuj_ por Sam Colop!

**Formato y guías para la codificación**

1. Partes
2. Capítulos
3. Líneas singulares
4. Paronomasia y grupos de líneas
 