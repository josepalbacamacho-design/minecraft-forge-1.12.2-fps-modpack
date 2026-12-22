# Minecraft Forge 1.12.2 FPS Modpack

Modpack público orientado a mejorar el rendimiento y la estabilidad de **Minecraft Java Edition 1.12.2** usando **Minecraft Forge**.

## Estado del proyecto

Este repositorio contiene inicialmente el inventario de mods. Los archivos `.jar` todavía no se han incluido; se añadirán después de confirmar las versiones exactas, dependencias, licencias y compatibilidad de cada mod.

## Mods planificados

### Motor de renderizado y dependencias

- Nothirium
- MixinBootstrap
- RenderLib
- Naughthirium

> Nota: `Nothirium` y `Naughthirium` aparecen como entradas distintas en la lista recibida. Conviene confirmar si son dos mods diferentes o si uno de los nombres es una variante tipográfica.

### Memoria RAM

- CensoredASM
- VintageFix
- Redirector

### Entidades

- EntityCulling
- Density Culling

### Otros

- Universal Tweaks
- Stellar Core
- Alfheim
- Fixeroo
- Fugue
- LoliASM
- PaperFixes
- Red Core
- Scalar Legacy
- ConfigAnytime
- RoughlyEnoughIDs

## Estructura prevista

```text
.
├── README.md
├── docs/
│   └── mods.md
├── config/
└── mods/
```

La carpeta `mods/` se usará para los archivos `.jar` finales y `config/` para las configuraciones exportadas del modpack.

## Objetivo de compatibilidad

- Minecraft Java Edition 1.12.2
- Minecraft Forge 1.12.2
- Perfil orientado a FPS, estabilidad y reducción del uso de memoria

## Próximos pasos

1. Confirmar el nombre correcto de `Nothirium`/`Naughthirium`.
2. Confirmar las versiones exactas de Forge y de cada mod.
3. Añadir los archivos `.jar` o sus fuentes oficiales.
4. Probar el arranque y revisar dependencias, conflictos y registros.
5. Documentar la configuración recomendada y el procedimiento de instalación.
