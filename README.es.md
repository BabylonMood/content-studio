# Content Studio

[English](README.md) · [Español](README.es.md)

Los lugares y las agencias chicas producen contenido de Instagram a los apurones, repitiendo formatos y perdiendo ideas entre chats y notas. Content Studio convierte el perfil, las fotos y el logo de un lugar en imágenes con marca de agua y texto listo para publicar, todo en un mismo lugar. Está pensado para locales, community managers y agencias que manejan varias cuentas y necesitan salida constante. Creás un lugar, cargás los archivos, analizás capturas de referencia de IG, elegís tipo de contenido e idioma, y exportás captions, stories, bios y fotos procesadas. Todo corre en local en un solo `index.html` con IndexedDB y localStorage, con integración opcional con Gemini o LM Studio para redactar.

## Flujo de trabajo

| Paso | Qué hace |
| --- | --- |
| Perfil | Nombre del lugar, @ de Instagram y datos de referencia |
| Fotos | Carga, mejora/upscale y conversión a JPEG |
| Marca de agua | Superpone el logo con posición, margen y opacidad configurables |
| Referencias IG | Analiza capturas de Instagram y deduce el estilo visual |
| Generar | Redacta el texto a partir de todo lo anterior |
| Exportar | Fotos procesadas, plantilla de post y texto final |

## Cómo usarlo

Abrí `index.html` con doble clic (funciona desde `file://`) o servilo local:

```bash
python3 -m http.server
# http://localhost:8000
```

1. Creá un lugar en la barra lateral.
2. Completá el perfil, cargá fotos y logo.
3. Aplicá la marca de agua y sumá capturas de referencia.
4. Elegí tipo e idioma, generá y copiá o exportá el resultado.

Tipos: caption de IG · ideas de stories · bio · sobre nosotros · misión y valores · llamado a voluntarios. En portugués, español e inglés.

## IA (opcional)

En Ajustes podés conectar Gemini o una instancia local de LM Studio. Sin eso, la app igual organiza los archivos y exporta una plantilla lista para completar a mano.

## Almacenamiento

Lugares, fotos y ajustes quedan en el equipo mediante IndexedDB y localStorage. No hay backend ni cuenta.

[Read in English](README.md)
