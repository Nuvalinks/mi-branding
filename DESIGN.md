# DESIGN.md — Nuvalinks Brand System
> Documento maestro de identidad visual y comunicación. Referencia para cualquier pieza de diseño, copy o comunicación de Nuvalinks.

---

## 1. Identidad de marca

**Nombre:** Nuvalinks  
**Tagline actual:** *IA y automatización con trato humano*  
**Dominio:** nuvalinks.com / nuvalinks.es  
**Sector:** Consultoría estratégica digital para clínicas de salud (B2B)  
**Mercado primario:** Andalucía — clínicas de 1–10 profesionales

### Posicionamiento
Nuvalinks no vende tecnología. Vende **visión, orden y un plan claro para escalar** con la credibilidad de alguien que conoce el sector sanitario desde dentro.

---

## 2. Paleta de colores

Extraída del HTML/CSS de nuvalinks.com y la demo fisio-granada-demo.netlify.app.

### Colores primarios

| Nombre | Hex | Uso |
|--------|-----|-----|
| **Azul Nuvalinks** | `#0A1628` | Fondo principal, header, footer, fondos oscuros |
| **Azul profundo** | `#0D1F3C` | Fondo cards, secciones alternadas |
| **Azul marino** | `#1A2F5E` | Bordes, separadores, elementos secundarios |

### Colores de acento

| Nombre | Hex | Uso |
|--------|-----|-----|
| **Cian eléctrico** | `#00D4FF` | CTAs principales, highlights, iconos activos |
| **Cian suave** | `#00B4D8` | Hover states, gradientes secundarios |
| **Azul eléctrico** | `#0096C7` | Links, elementos interactivos |

### Colores de texto

| Nombre | Hex | Uso |
|--------|-----|-----|
| **Blanco puro** | `#FFFFFF` | Títulos principales sobre fondo oscuro |
| **Blanco suavizado** | `#E8F0FE` | Cuerpo de texto sobre fondo oscuro |
| **Gris claro** | `#94A3B8` | Texto secundario, labels, metadata |
| **Gris medio** | `#64748B` | Placeholders, texto terciario |

### Colores de estado / soporte

| Nombre | Hex | Uso |
|--------|-----|-----|
| **Verde éxito** | `#10B981` | Confirmaciones, checkmarks, resultados positivos |
| **Ámbar atención** | `#F59E0B` | Advertencias, destacados secundarios |
| **Rojo error** | `#EF4444` | Errores, alertas |

### Gradientes definidos

```css
/* Gradiente principal — hero sections, CTAs */
background: linear-gradient(135deg, #0A1628 0%, #1A2F5E 50%, #0096C7 100%);

/* Gradiente acento — botones principales */
background: linear-gradient(90deg, #00D4FF 0%, #0096C7 100%);

/* Gradiente card — fondo de tarjetas */
background: linear-gradient(145deg, #0D1F3C 0%, #1A2F5E 100%);

/* Gradiente overlay — sobre imágenes */
background: linear-gradient(180deg, rgba(10,22,40,0) 0%, rgba(10,22,40,0.9) 100%);
```

---

## 3. Tipografía

### Fuentes en uso

| Rol | Fuente | Peso | Uso |
|-----|--------|------|-----|
| **Display / Hero** | Inter | 700–800 | H1, taglines principales |
| **Títulos sección** | Inter | 600–700 | H2, H3 |
| **Cuerpo** | Inter | 400–500 | Párrafos, descripciones |
| **Labels / UI** | Inter | 500–600 | Botones, badges, metadata |
| **Monospace / Código** | JetBrains Mono | 400 | Datos técnicos, snippets |

> **Regla:** Nuvalinks usa Inter como fuente única en todas las variantes de peso. Sin mezcla de familias. Limpio, moderno, legible en pantalla.

### Escala tipográfica

```
H1 (hero):        48–72px / weight 800 / line-height 1.1
H2 (sección):     32–40px / weight 700 / line-height 1.2
H3 (subsección):  22–28px / weight 600 / line-height 1.3
Body large:       18–20px / weight 400 / line-height 1.6
Body base:        16px    / weight 400 / line-height 1.7
Small / caption:  13–14px / weight 500 / line-height 1.5
```

### Uso de cursiva
Solo en fragmentos de énfasis dentro de titulares. Ejemplo: *"recupera tu vida"*, *"trato humano"*. Nunca en cuerpo de texto.

---

## 4. Logo y marca gráfica

### Logo
- **Formato:** Logotipo horizontal (wordmark + símbolo)
- **Versión oscura:** Logo en blanco/cian sobre fondo `#0A1628`
- **Versión clara:** Logo en azul oscuro sobre blanco (para documentos, firmas de email)
- **Espacio mínimo:** Padding equivalente a la altura de la "N" a cada lado
- **Tamaño mínimo:** 120px de ancho en digital

### Símbolo / Icono
El símbolo de Nuvalinks combina la idea de **conexión** (links) con **movimiento hacia arriba** (nuve = nube en valenciano/catalán, reminiscencia de escalabilidad). Forma geométrica limpia, sin degradados en el símbolo aislado.

### Lo que nunca se hace con el logo
- No estirar ni deformar
- No aplicar sombras ni efectos de brillo
- No usar sobre fondos que no tengan contraste suficiente
- No cambiar los colores corporativos por otros

---

## 5. Elementos gráficos y estilo visual

### Estilo general
**Dark mode first.** Nuvalinks existe principalmente sobre fondos oscuros azul marino. La interfaz transmite **precisión tecnológica con calidez humana** — no es frío ni intimidante.

### Elementos característicos

**Cards con glassmorphism sutil:**
```css
background: rgba(13, 31, 60, 0.8);
border: 1px solid rgba(0, 212, 255, 0.15);
border-radius: 12px;
backdrop-filter: blur(8px);
```

**Línea de acento cian:**
Usada debajo de títulos de sección, en el lado izquierdo de quotes, en separadores de contenido.

**Puntos de conexión / nodos:**
Elemento gráfico recurrente que refuerza la idea de red, automatización y flujo de procesos. Aparece en fondos como patrón sutil, con opacidad baja (`rgba(0, 212, 255, 0.05)–0.1`).

**Iconografía:**
- Estilo: line icons (trazo, sin relleno sólido)
- Librería de referencia: Lucide Icons / Heroicons
- Grosor de trazo: 1.5–2px
- Color: `#00D4FF` o `#FFFFFF` según contexto

**Badges / Etiquetas:**
```css
background: rgba(0, 212, 255, 0.1);
border: 1px solid rgba(0, 212, 255, 0.3);
color: #00D4FF;
border-radius: 20px;
padding: 4px 12px;
font-size: 13px;
font-weight: 600;
```

### Imágenes y fotografía
- Tono: profesional pero cercano, luz natural
- Para clientes: fotos de clínicas reales, no banco de imágenes genérico
- Para Nuvalinks: sin caras genéricas de stock — preferir ilustraciones, iconos o capturas de interfaces reales
- Overlay oscuro obligatorio cuando hay texto sobre imagen

### Espaciado y layout
- Grid: 12 columnas / max-width `1200px`
- Padding de sección: `80px–120px` vertical
- Border-radius en cards: `12–16px`
- Border-radius en botones: `8px`

---

## 6. Botones y CTA

### Botón primario
```css
background: linear-gradient(90deg, #00D4FF, #0096C7);
color: #0A1628;
font-weight: 700;
border-radius: 8px;
padding: 14px 28px;
font-size: 16px;
/* Hover: */
box-shadow: 0 0 20px rgba(0, 212, 255, 0.4);
```

### Botón secundario (outline)
```css
background: transparent;
border: 1.5px solid #00D4FF;
color: #00D4FF;
font-weight: 600;
border-radius: 8px;
padding: 13px 27px;
```

### Texto CTA más usados
- "Reservar llamada de 30 min"
- "Ver cómo funciona"
- "Empezar diagnóstico"
- "Solicitar consulta gratuita"

---

## 7. Tono de voz

### Personalidad de marca

| Atributo | Descripción |
|----------|-------------|
| **Directo** | Sin rodeos. Va al grano. Respeta el tiempo del lector. |
| **Experto sin arrogancia** | Sabe de lo que habla, pero no lo friega. Habla de igual a igual. |
| **Humano** | No robótico. No corporativo. Usa contracciones y lenguaje natural. |
| **Orientado a resultados** | Todo lo que dice conecta con un impacto concreto en el negocio. |
| **Cercano pero profesional** | Tuteo siempre. Sin informalidad excesiva. |

### Cómo escribe Nuvalinks

**Párrafos cortos.** Máximo 3 líneas por párrafo en web y email.

**Verbos de acción al inicio.** "Detectamos, mapeamos, resolvemos." No: "Nuvalinks se dedica a..."

**Especificidad sobre generalidad.** "48 horas de trabajo real" en lugar de "proceso exhaustivo".

**Sin humo.** Nada de "soluciones innovadoras", "ecosistemas digitales", "transformamos negocios holísticamente".

**Números cuando existen.** "58 clínicas analizadas en Granada", "30 minutos de llamada", "800€ de inversión".

---

## 8. Frases y palabras que NUNCA usa Nuvalinks

### Frases prohibidas
```
❌ "Soluciones innovadoras para el sector salud"
❌ "Transformación digital integral"
❌ "Potenciamos tu negocio"
❌ "Ecosistema digital"
❌ "Sinergia"
❌ "A medida de tus necesidades" (cliché vacío)
❌ "Llave en mano"
❌ "¿Te imaginas que...?" (apertura de ventas forzada)
❌ "Somos tu partner estratégico"
❌ "En Nuvalinks creemos que..." (intro débil)
❌ "El mundo digital está cambiando" (obvio)
❌ "Es el momento de dar el salto"
❌ "Con nosotros, nada será lo mismo"
❌ "Expertos en tecnología de vanguardia"
❌ "Soluciones 360"
```

### Palabras prohibidas
```
❌ Sinergia
❌ Holístico
❌ Vanguardia
❌ Disruptivo
❌ Innovador (sin contexto concreto)
❌ Potenciar
❌ Empoderamiento
❌ Escalable (sin explicar cómo)
❌ Ecosistema
❌ Paradigma
❌ Aprovechar el potencial
❌ Soluciones (a secas, sin especificar qué)
```

### Por qué
Estas palabras y frases son genéricas, no dicen nada concreto y hacen que Nuvalinks suene igual que cualquier otra agencia de marketing digital. La propuesta de valor de Nuvalinks es la especificidad: sabe exactamente qué hay roto en una clínica de 3 personas y cómo arreglarlo. El lenguaje debe reflejarlo.

---

## 9. Frases que SÍ usa Nuvalinks

### Frases de posicionamiento
```
✅ "Antes de automatizar, necesitas saber qué está fallando."
✅ "48 horas de análisis real. Un roadmap que puedes ejecutar."
✅ "No vendes más porque el proceso de reserva tiene 4 pasos de más."
✅ "Conocemos el sector desde dentro. Somos del gremio."
✅ "La tecnología no resuelve una mala operativa. El diagnóstico sí."
✅ "Sin reunión de descubrimiento, no hay precio. Es la regla."
```

### Frases de cierre / CTA
```
✅ "30 minutos. Sin compromiso. Con resultado."
✅ "Te digo exactamente qué cambiaría en tu clínica."
✅ "Primero entiendo tu negocio, luego propongo."
```

---

## 10. Aplicaciones de la marca

### Email (firma)
```
Javier Sayago
Fundador — Nuvalinks
javier@nuvalinks.com | nuvalinks.com
```
Sin cargos inventados. Sin "CEO & Founder". Solo lo necesario.

### LinkedIn (perfil)
**Titular:** Fundador de Nuvalinks | Consultoría Estratégica Digital para Clínicas de Salud | Granada

**Estilo de posts:**
- Primera línea como gancho (pregunta, dato, observación)
- Cuerpo corto (5–8 párrafos de 1–2 líneas)
- Sin hashtags en exceso (máximo 3, relevantes)
- Voz personal, no institucional

### Documentos (propuestas, diagnósticos)
- Fondo blanco o gris muy claro `#F8FAFC`
- Acento azul `#0A1628` para cabeceras
- Acento cian `#00D4FF` para highlights y separadores
- Fuente: Inter (Google Fonts) o sistema sans-serif equivalente
- Nunca Comic Sans, Times New Roman, ni fuentes decorativas

### WhatsApp Business / mensajes directos
- Tono más informal pero siempre con propósito
- Sin audios para outreach en frío
- Máximo 3 líneas por mensaje en primer contacto

---

## 11. Demo de clientes (referencia)

**URL:** fisio-granada-demo.netlify.app  
Esta demo muestra el nivel de ejecución que Nuvalinks entrega. Sirve como:
- Prueba tangible de capacidad real
- Referencia de estilo visual para clientes del sector salud
- Ancla de conversación comercial ("esto es lo que te construiríamos")

El estilo visual de las demos de cliente puede diferir del branding de Nuvalinks — se adapta al sector y clínica — pero mantiene los estándares de calidad, legibilidad y UX.

---

## 12. Resumen rápido — Cheat sheet

```
COLORES CLAVE
  Fondo oscuro:    #0A1628
  Fondo card:      #0D1F3C
  Acento principal: #00D4FF
  Texto principal:  #FFFFFF
  Texto secundario: #94A3B8

TIPOGRAFÍA
  Fuente única: Inter (Google Fonts)
  Pesos: 400 / 500 / 600 / 700 / 800

TONO
  Directo · Específico · Sin humo · Tuteo · Orientado a resultados

NUNCA
  Sinergia / Innovador / Ecosistema / Soluciones / Holístico

SIEMPRE
  Números concretos · Verbos de acción · Párrafos cortos
```

---

*Última actualización: junio 2026 — Nuvalinks Brand System v1.0*
