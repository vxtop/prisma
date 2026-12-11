<p align="center"><img src="docs/assets/logo.svg" alt="Prisma" width="96"></p>

<p align="center"><b>Español</b> · <a href="README.en.md">English</a></p>

<a href="https://vxtop.github.io/prisma/">
  <img src="docs/hero.webp" width="100%" alt="Prisma: conversación con Claude en un espacio 3D de carpetas como cubos">
</a>

<h1 align="center">Prisma</h1>

<p align="center"><b>Una interfaz 3D para Claude en tu propio equipo.</b></p>

<p align="center">
  <a href="https://vxtop.github.io/prisma/"><img src="https://img.shields.io/badge/web-vxtop.github.io%2Fprisma-1768B5?style=flat-square" alt="Web"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/licencia-Apache%202.0-blue?style=flat-square" alt="Licencia Apache 2.0"></a>
  <img src="https://img.shields.io/badge/Node.js-18.15%2B-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js 18.15+">
  <img src="https://img.shields.io/badge/three.js-incluido-000000?style=flat-square&logo=threedotjs&logoColor=white" alt="three.js">
  <img src="https://img.shields.io/badge/Claude%20Code-asistente-D97757?style=flat-square&logo=claude&logoColor=white" alt="Claude Code">
</p>

<p align="center"><a href="docs/asistente.md">Asistente</a> · <a href="docs/guia.md">Guía</a> · <a href="docs/arquitectura.md">Arquitectura</a> · <a href="CHANGELOG.md">Cambios</a> · <a href="ROADMAP.md">Hoja de ruta</a></p>

## Qué es

Hablas con Claude en un espacio oscuro: cada carpeta es un cubo, los programas flotan por encima y todo lo que Claude mira o cambia se ilumina delante de ti.

Prisma nace de [vxtop](https://github.com/vxtop/vxtop), de virtuanista (ver [NOTICE](NOTICE)). Son dos proyectos distintos de la misma autoría:

| | Prisma | [vxtop](https://github.com/vxtop/vxtop) |
|---|---|---|
| Para qué | Hablar con Claude y trabajar con él | Ver qué está haciendo tu equipo |
| Puede cambiar archivos | Sí, en modo trabajo y dentro de una carpeta | Nunca |
| Carpetas | Cubos a los que se entra, con cubos dentro | Cubos de 27 celdas de datos |
| El color indica | El tipo de contenido | Quién ha tocado cada archivo |
| Necesita Claude Code | Para el asistente | No |
| Puerto y datos | 4828, `~/.prisma` | 4827, `~/.vxtop` |

## Características

- **Hablar con Claude desde el espacio.** La barra usa el Claude Code que ya tienes instalado y con la sesión iniciada (el independiente o la copia que descarga Claude Desktop), con todas las cuentas del equipo. Sin claves de API ni pantalla de inicio de sesión.
- **Modo observar** (por defecto): Claude solo puede mirar. Inspecciona carpetas, archivos, procesos y sesiones de IA con un servidor MCP de solo lectura, y responde abriendo cubos, enfocándolos y ordenando espacios.
- **Modo trabajo**: Claude puede editar archivos dentro de la carpeta del cubo seleccionado, nunca fuera de ella, y nunca ejecuta programas.
- **Vista en vivo**: las carpetas se iluminan cuando algo las toca y unas partículas muestran quién ha tocado cada archivo: Claude con su propio color, tú en perla y los demás programas en plata.
- **Sistema, tareas, árbol, galería y visores** heredados de vxtop, todos de solo lectura.

### El lenguaje del color

Cada color nombra un tipo de cosa y nunca cambia de significado:

| Gema | Hex | Significado |
|---|---|---|
| Zafiro | `#1768B5` | Código |
| Esmeralda | `#269B65` | Datos |
| Oro | `#E6B844` | Documentos y medios |
| Plata | `#AEB9C5` | Carpetas, unidades y otros programas |
| Rubí | `#C52235` | Ejecutables, borrados y errores |
| Ónice | `#252B35` | Superficies: cubos y paneles de grafeno mate |
| Perla | `#F0EBDD` | Texto y tu propia actividad |

Claude conserva su propio color (`#D97757`).

## Vista

![Carpetas y archivos como cubos en Prisma](docs/assets/hero.png)

## Empezar

Necesitas:

- Node.js 18.15 o superior (sin dependencias de npm)
- Chrome o Edge
- Claude Code instalado y con la sesión iniciada, para el asistente
- Windows es la plataforma más completa; Linux funciona; macOS no está probado

```sh
git clone https://github.com/vxtop/prisma.git
cd prisma
node server.js           # http://127.0.0.1:4828/
npm run dev              # lo mismo, con recarga en caliente de la interfaz y reinicios seguros del servidor
```

En Windows, haz doble clic en `prisma.vbs` para abrirlo en su propia ventana.

Los datos están en `~/.prisma` (índices, escenas, token y sesiones del asistente). Prisma nunca los comparte con vxtop.

## Cómo funciona

Prisma es una aplicación web local, como vxtop: un servidor Node.js (`server.js`) que lee el equipo y un cliente three.js que lo dibuja, sin dependencias de npm y sin paso de compilación. El asistente (`assistant.js`) arranca tu Claude Code en modo restringido y sin herramientas que ejecuten comandos; en modo observar solo tiene el servidor MCP de solo lectura de Prisma (`mcp.js`), y en modo trabajo recibe además herramientas de archivos limitadas a la carpeta elegida.

- [Asistente](docs/asistente.md): instalaciones, cuentas, aislamiento, modo trabajo y recarga en caliente
- [Guía](docs/guia.md) · [Arquitectura](docs/arquitectura.md) · [Registro de cambios](CHANGELOG.md)
- En inglés: [Assistant](docs/assistant.md) · [Guide](docs/en/guide.md) · [Architecture](docs/architecture.md)

## Licencia

[Apache 2.0](LICENSE). Conserva [NOTICE](NOTICE) al redistribuir.

---

<p align="center">Hecho por <a href="https://github.com/virtuanista">Pepe Alvar</a> · <a href="https://virtuanista.github.io/">Portafolio</a> · <a href="https://virtuanista.github.io/p/prisma/">Ficha del proyecto</a></p>
