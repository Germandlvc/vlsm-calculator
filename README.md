# 🌐 Calculadora de Subneteo VLSM — Herramientas de Apoyo Estudiantil

<p align="center">
  <img alt="Licencia MIT" src="https://img.shields.io/badge/Licencia-MIT-blue?style=for-the-badge"/>
  <img alt="Código abierto" src="https://img.shields.io/badge/Código_Abierto-Sí-success?style=for-the-badge"/>
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-Sin_dependencias-orange?style=for-the-badge&logo=html5&logoColor=white"/>
  <img alt="ITC" src="https://img.shields.io/badge/ITC-Culiacán-red?style=for-the-badge"/>
</p>

<p align="center">
  <strong>Una herramienta web interactiva, gratuita y de código abierto para calcular subredes VLSM<br/>
  (Variable Length Subnet Mask), orientada a estudiantes de ingeniería en redes.</strong>
</p>

<p align="center">
  🔗 <strong><a href="https://Germandlvc.github.io/vlsm-calculator/">Ver demo en vivo → GitHub Pages</a></strong>
</p>

---

## 🎯 Propósito e Impacto Social / Comunitario

Esta herramienta nació de una necesidad concreta dentro de las aulas del **Instituto Tecnológico de Culiacán (ITC)**: estudiantes de las carreras de Ingeniería en Sistemas Computacionales, Ingeniería en Informática e Ingeniería en Redes que enfrentan dificultades al resolver ejercicios de direccionamiento IP con máscara de longitud variable (VLSM), un tema fundamental en la materia de **Redes de Computadoras**.

### El problema que resuelve

El cálculo manual de subredes VLSM es un proceso propenso a errores humanos:

- **Ordenar** las subredes de mayor a menor demanda de hosts.
- **Calcular** la potencia de 2 adecuada para cada bloque.
- **Determinar** la dirección de red, máscara, broadcast y rango de hosts útiles.
- **Verificar** que los bloques no se solapen ni excedan el espacio de la red base.

Un solo error aritmético puede invalidar todo el ejercicio, generando frustración y desmotivación. Muchos estudiantes, especialmente en sus primeros semestres, no tienen acceso a herramientas de validación confiables, gratuitas y sin instalación.

### Cómo impacta a la comunidad estudiantil

| Beneficio | Descripción |
|-----------|-------------|
| 🆓 **Acceso gratuito y universal** | Al estar publicada en GitHub Pages, cualquier estudiante con conexión a internet puede usarla sin crear cuentas ni pagar suscripciones. También puede ejecutarse sin internet descargando un solo archivo `.html`. |
| 📚 **Validación inmediata de laboratorios** | Los estudiantes pueden verificar sus cálculos manuales antes de entregar una práctica, identificando exactamente dónde cometieron un error. Esto convierte la herramienta en un tutor digital de retroalimentación inmediata. |
| 📉 **Reducción del índice de reprobación** | La materia de Redes de Computadoras históricamente presenta altos índices de reprobación en las ingenierías tecnológicas. Proporcionar herramientas de práctica guiada reduce la brecha entre la teoría del aula y la resolución de problemas reales. |
| 🚀 **Fomento de la confianza estudiantil** | Al poder comprobar sus respuestas, los alumnos desarrollan seguridad en su proceso de aprendizaje, lo que reduce la deserción asociada a la desmotivación por fracasos repetidos. |
| 🌍 **Alcance más allá del ITC** | Al ser código abierto, cualquier institución educativa de México y Latinoamérica puede adoptarla, adaptarla o mejorarla para sus propios entornos de enseñanza. |
| ♻️ **Sostenibilidad** | Al no requerir servidor, base de datos ni dependencias externas, la herramienta tiene un costo de mantenimiento prácticamente nulo, garantizando su disponibilidad a largo plazo. |

> *"Las mejores herramientas de enseñanza son las que están disponibles en el momento exacto en que el estudiante las necesita."*

Esta calculadora es parte de un esfuerzo más amplio del **Voluntariado Estudiantil del ITC** por producir materiales didácticos digitales abiertos que democraticen el acceso a recursos de calidad para la educación en tecnología.

---

## ✨ Características

- ✅ **Sin instalación** — Solo un archivo `.html`. Abre en cualquier navegador moderno.
- ✅ **Interfaz moderna y responsiva** — Diseño tipo dashboard con tema oscuro profesional.
- ✅ **Subredes dinámicas** — Agrega o elimina subredes con animaciones fluidas.
- ✅ **Cálculo VLSM preciso** — Ordena automáticamente por demanda de hosts y asigna bloques mínimos.
- ✅ **Tabla de resultados completa** — Muestra red, máscara, CIDR, primera IP, última IP, broadcast y eficiencia.
- ✅ **Tarjetas de detalle** — Resumen técnico individual por cada subred calculada.
- ✅ **Exportar como CSV** — Copia los resultados para pegarlos en Excel o Google Sheets.
- ✅ **Función de impresión** — Imprime la tabla de resultados para tus reportes de laboratorio.
- ✅ **Atajo de teclado** — `Ctrl + Enter` para calcular rápidamente.
- ✅ **Validación de errores** — Mensajes claros cuando la IP es inválida o el espacio es insuficiente.

---

## 🚀 Cómo usar la calculadora

### Paso 1 — Ingresa la dirección base

En la sección **"Espacio de Direcciones Base"**, escribe la dirección IP de tu red principal en el campo **"Dirección IP Base"** (por ejemplo: `192.168.1.0`) y selecciona el prefijo CIDR del bloque disponible (por ejemplo: `/24`).

### Paso 2 — Define tus subredes

En la sección **"Definición de Subredes"**, la calculadora ya incluye cuatro subredes de ejemplo. Puedes:
- **Editar** el nombre y la cantidad de hosts de cada fila.
- Hacer clic en **"+ Agregar Subred"** para añadir más segmentos.
- Hacer clic en el botón **✕** de cada fila para eliminar una subred.
- Hacer clic en **"Limpiar todo"** para empezar de cero.

### Paso 3 — Calcula

Presiona el botón **"Calcular VLSM"** (o usa `Ctrl + Enter`). La herramienta:

1. Ordena las subredes de mayor a menor demanda de hosts.
2. Asigna el bloque mínimo necesario para cada una (potencia de 2).
3. Genera la tabla de resultados y las tarjetas de detalle.

### Paso 4 — Exporta o imprime

- Usa **"Copiar CSV"** para exportar a Excel o Google Sheets.
- Usa **"Imprimir"** para obtener una copia física para tu reporte de laboratorio.

### Ejemplo completo

| Red Base | `192.168.1.0/24` |
|---|---|
| **Subred A** | LAN Administración — 50 hosts → `/26` (62 hosts útiles) |
| **Subred B** | LAN Producción — 25 hosts → `/27` (30 hosts útiles) |
| **Subred C** | LAN Invitados — 10 hosts → `/28` (14 hosts útiles) |
| **Subred D** | WAN Enlace — 2 hosts → `/30` (2 hosts útiles) |

---

## 📐 ¿Cómo funciona VLSM?

VLSM (**Variable Length Subnet Mask**) es una técnica de subredes que permite dividir un bloque de direcciones IP en bloques de **tamaño variable**, asignando a cada segmento exactamente el espacio que necesita. A diferencia del subredes de longitud fija, evita el desperdicio de direcciones.

**Algoritmo VLSM paso a paso:**

1. Ordenar subredes de mayor a menor número de hosts requeridos.
2. Para cada subred, encontrar el número de bits de host `n` tal que `2ⁿ - 2 ≥ hosts_requeridos`.
3. El tamaño del bloque es `2ⁿ` y el prefijo es `/(32 - n)`.
4. Asignar el bloque empezando desde la dirección actual, verificando alineación.
5. La siguiente subred inicia justo después del broadcast del bloque anterior.

---

## 🛠️ Tecnologías utilizadas

| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| **HTML5** | Estándar W3C | Estructura semántica de la interfaz |
| **CSS3** | Estándar W3C | Diseño, animaciones y tema oscuro |
| **Vanilla JavaScript** | ES2020+ | Lógica de cálculo VLSM y manipulación del DOM |
| **Google Fonts** | CDN | Tipografías Inter y JetBrains Mono |

> **Cero dependencias externas de runtime.** No usa React, Vue, jQuery ni ningún framework. El archivo `.html` es completamente autocontenido para funcionar offline (excepto las fuentes de Google Fonts).

---

## 📁 Estructura del Repositorio

```
vlsm-calculator/
├── index.html    ← Aplicación completa (HTML + CSS + JS)
└── README.md     ← Este archivo
```

---

## 🌐 Publicar en GitHub Pages

1. Sube el repositorio a GitHub.
2. Ve a **Settings → Pages**.
3. En **Source**, selecciona la rama `main` y la carpeta `/ (root)`.
4. Haz clic en **Save**.
5. En pocos minutos tu calculadora estará disponible en:
   `https://Germandlvc.github.io/vlsm-calculator/`

---

## 🤝 Contribuir

¡Las contribuciones son bienvenidas! Si eres estudiante o docente y quieres mejorar esta herramienta:

1. Haz un **Fork** del repositorio.
2. Crea una rama: `git checkout -b feature/nueva-funcionalidad`
3. Realiza tus cambios y haz commit: `git commit -m 'feat: agregar soporte para IPv6'`
4. Abre un **Pull Request** describiendo tu mejora.

### Ideas para contribuir

- [ ] Soporte para **IPv6** básico
- [ ] **Visualización gráfica** del mapa de direcciones (diagrama de bloques)
- [ ] Modo **paso a paso** con explicación didáctica de cada cálculo
- [ ] **Tabla de referencia de máscaras** integrada
- [ ] Exportación a **PDF** nativa
- [ ] Soporte para modo de **contraste alto** (accesibilidad)

---

## 📜 Licencia

Distribuido bajo la **Licencia MIT**. Consulta el archivo `LICENSE` para más información.

```
MIT License — Copyright (c) 2024 Voluntariado Estudiantil, Instituto Tecnológico de Culiacán.
Se permite el uso, copia, modificación y distribución de forma libre,
siempre que se conserve este aviso de copyright.
```

---

## 👥 Créditos

Desarrollado con ❤️ por el **Voluntariado Estudiantil del Instituto Tecnológico de Culiacán**
como parte de la iniciativa de software educativo de código abierto para la comunidad
estudiantil de ingeniería.

> *Si esta herramienta te ayudó en tus estudios, considera darle una ⭐ al repositorio y compartirla con tus compañeros.*

---

<p align="center">
  <sub>Instituto Tecnológico de Culiacán · Culiacán, Sinaloa, México · 
  <a href="https://github.com/Germandlvc/vlsm-calculator">github.com/Germandlvc/vlsm-calculator</a></sub>
</p>
