# Calculadora de Subneteo VLSM — Herramientas de Apoyo Estudiantil

![Licencia MIT](https://img.shields.io/badge/Licencia-MIT-blue?style=flat-square)
![ITC](https://img.shields.io/badge/ITC-Culiacan-red?style=flat-square)
![Sin dependencias](https://img.shields.io/badge/Dependencias-Ninguna-success?style=flat-square)
![HTML5](https://img.shields.io/badge/Vanilla-HTML_%2F_CSS_%2F_JS-orange?style=flat-square)

Herramienta web interactiva y gratuita para calcular subredes VLSM (Variable Length Subnet Mask), orientada a estudiantes de ingeniería en redes del **Instituto Tecnológico de Culiacán**.

**Demo en vivo:** [Germandlvc.github.io/vlsm-calculator](https://Germandlvc.github.io/vlsm-calculator/)

---

## Propósito e Impacto Social / Comunitario

La materia de Redes de Computadoras presenta históricamente altos índices de reprobación en las carreras de ingeniería. El cálculo manual de subredes VLSM es un proceso propenso a errores: ordenar subredes por demanda, calcular potencias de 2, determinar máscaras y verificar que los bloques no se solapen puede invalidar todo un ejercicio con un solo error aritmético.

Esta herramienta busca reducir esa brecha de tres formas concretas:

- **Validación inmediata.** El estudiante puede comprobar sus cálculos manuales antes de entregar una práctica, identificando exactamente dónde cometió un error. Funciona como un tutor de retroalimentación instantánea.
- **Acceso sin barreras.** Al estar publicada en GitHub Pages y funcionar como un solo archivo `.html`, cualquier estudiante puede usarla sin instalar software, sin crear cuentas y sin conexión a internet.
- **Alcance abierto.** Al ser código abierto, cualquier institución educativa de México y Latinoamérica puede adoptarla o adaptarla para sus propios entornos de enseñanza sin costo alguno.

Desarrollada por el **Voluntariado Estudiantil del ITC** como parte de una iniciativa de materiales didácticos digitales abiertos.

---

## Características

- Entrada de dirección IP base con selector de prefijo CIDR (/8 a /30)
- Subredes dinámicas: agrega, edita o elimina filas sin recargar la página
- Cálculo VLSM automático: ordena por demanda y asigna el bloque mínimo necesario
- Tabla de resultados con: dirección de red, máscara decimal, prefijo CIDR, primera IP útil, última IP útil, broadcast y porcentaje de utilización
- Tarjetas de detalle individual por subred
- Exportación a CSV (compatible con Excel y Google Sheets)
- Función de impresión para reportes de laboratorio
- Validación de errores descriptiva
- Atajo de teclado `Ctrl + Enter` para calcular
- Sin instalación: un solo archivo `.html`

---

## Uso

1. Ingresa la dirección IP base (ej. `192.168.1.0`) y selecciona el prefijo CIDR.
2. Agrega cada subred con su nombre y la cantidad de hosts requeridos.
3. Presiona **Calcular VLSM**.
4. Revisa la tabla de resultados. Usa **Copiar CSV** o **Imprimir** para exportar.

### Ejemplo

| Subred | Hosts requeridos | Bloque asignado |
|--------|-----------------|-----------------|
| LAN Administración | 50 | /26 — 62 hosts útiles |
| LAN Producción | 25 | /27 — 30 hosts útiles |
| LAN Invitados | 10 | /28 — 14 hosts útiles |
| WAN Enlace | 2 | /30 — 2 hosts útiles |

---

## Tecnologías

| Tecnología | Uso |
|------------|-----|
| HTML5 | Estructura semántica |
| CSS3 | Diseño y animaciones |
| JavaScript (ES2020) | Lógica de cálculo VLSM |
| Google Fonts | Tipografías Inter y JetBrains Mono |

Sin frameworks, sin dependencias de runtime.

---

## Contribuir

Los pull requests son bienvenidos. Algunas ideas:

- Visualización gráfica del mapa de direcciones
- Modo paso a paso con explicación didáctica
- Soporte básico para IPv6
- Exportación a PDF

---

## Licencia

MIT — Copyright (c) 2024 Voluntariado Estudiantil, Instituto Tecnológico de Culiacán.

---

*Instituto Tecnológico de Culiacán · Culiacán, Sinaloa, México*
