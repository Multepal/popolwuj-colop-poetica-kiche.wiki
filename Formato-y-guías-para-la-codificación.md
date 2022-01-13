Nota: Para una introducción a la codificación de textos usando TEI, se recomienda [esta lección del ProgrammingHistorian en español](https://programminghistorian.org/es/lecciones/introduccion-a-tei-1)

**Formato y guías para la codificación**

Los temas de esta guía:

1. Partes 
2. Capítulos 
3. Líneas y tabulación
4. Numeración de páginas
5. Notas

## **1. Partes**

Colop divide el texto en cinco partes. Cada parte se nombra en números K'iche's. El orden del texto:
1. Nab'e
2. Ukab'
3. Rox
4. Ukaj
5. Ro'

Vamos a codificar estas partes con el elemento y atributo siguiente: `<div type="nima-tasik">`. El atributo `@type` indica el nombre de esta división en K'iche' como "sección mayor". Este elemento define la división más grande del texto.

El primer elemento hijo del `<div>` es `<head>`, donde se pone el nombre de la parte (en mayúscula) como aparece en el texto. Por ejemplo:

```
<div type="nima-tasik">
     <head>NAB'E</head>
```

## **2. Capítulos**

El capítulo es la división siguiente del texto. Aparecen en el texto como líneas grises, en mayúscula, y en letras negritas. El capítulo se codifica usando el elemento `<lg>` y el atributo `@type` con el valor `tasik` ("sección" en K'iche', recomendado por Ajpub' Pablo García Ixmatá), y el atributo `@xml:id` con el valor `lgPARTE.CAPÍTULO`. Por ejemplo, el primer capítulo en la primera parte (NAB'E) sería `lg1.01`.

El encabezado del capítulo funciona a la vez como encabezado que parte del mismo texto. Aquí nombraremos como el título del capítulo interactúa con el texto, y como cada caso se realiza en la codificación. En particular, el elemento `<seg>` se usará para indicar el encabezado para no interrupir la codificación.

_Primer caso_: El título del capítulo es distinto del texto del capítulo


```
<lg n='0' xml:id='lg1.01" type="tasik">
     <l n='1'><seg rend='caps' type='uwach-tasik'>ARE' UXE' OJER TZIJ WARAL K'ICHE' UB'I'</seg></l>
```

_Segundo caso_: El título del capítulo interactúa con el texto del capítulo

```
K'EJE K'UT UTIJOB'EXIK CHIK WINAQ TZ'AQ
                            WINAQ B'IT KUMAL Tz'aqol
                                             B'itol;
                                             Alom
                                             K'ajolom;

                                             (Colop 1999: 30)
```

```
<lg xml:id='lg0PART.SECTION' type='tasik'>
<l n='x'><seg rend='caps' type='uwach-tasik'>K'EJE K'UT UTIJTOB'EXIK CHIK WINAQ TZ'AQ,</l>
<l n='x+1'><space quantity="29" unit="chars" /><seg rend='caps' type='uwach-tasik'>WINAQ B'IT KUMAL</seg> Tz'aqol</l>
<l n='x+2'><space quantity="46" unit="chars" />B'itol;</l>
<l n='x+3'><space quantity="46" unit="chars" />Alom,</l>
<l n='x+4'><space quantity="46" unit="chars" />K'ajolom;</l>*
```
*Discusión del uso del elemento `<space>` más tarde.

## **3. Líneas y tabulación**

## **4. Numeración de páginas**

## **5. Notas**
