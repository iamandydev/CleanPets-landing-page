# Clean Pets - Landing Page

Landing page para **Clean Pets**, un servicio profesional de grooming (estética animal) con enfoque en el bienestar emocional de las mascotas y la comodidad de sus dueños.

## Tabla de Contenidos

- [Descripción](#descripción)
- [Propuesta de Valor](#propuesta-de-valor)
- [Inicio Rápido](#inicio-rápido)
- [Estructura del Proyecto](#estructura-del-proyecto)
- [Stack Tecnológico](#stack-tecnológico)
- [Secciones del Sitio](#secciones-del-sitio)
- [Paleta de Colores](#paleta-de-colores)
- [Características](#características)
- [Valores de Marca](#valores-de-marca)

---

## Descripción

Clean Pets es una landing page que comunica la esencia de la marca: una experiencia de grooming sin estrés, cómoda y confiable, directamente en el hogar del cliente.

El sitio web transmite calma, profesionalismo y confianza, utilizando una estética visual sobria y elegante con tonos verdes que evocan naturaleza y bienestar.

## Propuesta de Valor

> Ofrecemos grooming profesional que cuida la tranquilidad de tu mascota y te ahorra tiempo, brindando una experiencia cómoda, segura y sin estrés.

**Tagline:** Calma y bienestar animal

**Slogan:** Menos estrés para tu mascota, más comodidad para ti

---

## Inicio Rápido

### Requisitos

- Node.js v14 o superior
- npm

### Instalación

```bash
npm install
```

### Uso

```bash
npm start
```

El servidor se iniciara en `http://localhost:3000`

---

## Estructura del Proyecto

```
landing-page/
├── public/
│   ├── index.html          # Pagina principal con CSS inline
│   └── imgs/               # Recursos de imagenes
│       ├── ben-pitasky-0DrmE8Gv9S0-unsplash.jpg
│       ├── pexels-goochie-poochie-19145881.jpg
│       ├── pexels-helenalopes-27176310.jpg
│       ├── pexels-helenalopes-27177026.jpg
│       ├── pexels-helenalopes-4453156.jpg
│       └── pexels-valeriya-14095693.jpg
├── server.js               # Servidor Express
├── package.json            # Configuracion del proyecto
└── README.md               # Documentacion
```

---

## Stack Tecnologico

- **Runtime:** Node.js
- **Framework:** Express.js v5
- **Frontend:** HTML5, CSS3
- **Protocolo:** HTTP

---

## Secciones del Sitio

| Seccion | Descripcion |
|---------|-------------|
| **Header** | Navegacion sticky con logo animado y enlaces |
| **Hero** | Imagen de fondo con overlay, titulo, tagline y CTA |
| **Historia** | Texto + imagen en grid responsive |
| **Mision y Vision** | Dos tarjetas con objetivos de la empresa |
| **Valores** | Tres valores de marca en tarjetas interactivas |
| **Servicios** | Grid de 6 servicios con imagen e icono |
| **Contacto** | Informacion de contacto directo |
| **Footer** | Copyright y lema interno |

---

## Paleta de Colores

| Color | Hex | Uso |
|-------|-----|-----|
| Primario | `#344945` | Header, hero, footer, titulos |
| Acento | `#7DAA92` | Botones, tagline, underline nav |
| Secundario | `#685C54` | Textos descriptivos, subtitulos |
| Fondo | `#E0DCD1` | Secciones alternas, tarjetas servicios |
| Blanco | `#FFFFFF` | Tarjetas, texto sobre fondos oscuros |

---

## Caracteristicas

### Diseno Responsivo
- Adaptacion fluida a dispositivos moviles y escritorio
- Grid de columnas que se ajustan automaticamente

### Animaciones CSS
- **Logo:** Animacion flotante continua
- **Hero:** Entrada en secuencia con fade-up
- **Imagen hero:** Zoom suave de entrada
- **Boton CTA:** Efecto pulse continuo
- **Scroll reveal:** Elementos aparecen al hacer scroll
- **Hover effects:**
  - Navegacion: underline animado
  - Botones: escala + glow
  - Tarjetas: elevacion + borde inferior
  - Imagenes: zoom suave
  - Iconos: rotacion y escala

### Navegacion
- Header sticky con scroll suave
- Enlaces ancla a secciones internas

---

## Valores de Marca

| Valor | Descripcion |
|-------|-------------|
| **Calma Primero** | Priorizamos el bienestar emocional de cada mascota, brindando una experiencia tranquila, respetuosa y libre de estres. |
| **Comodidad Real** | Llevamos un servicio profesional hasta la puerta del hogar, adaptandonos al estilo de vida del cliente. |
| **Confianza Transparente** | Construimos relaciones basadas en la honestidad, la comunicacion clara y el cuidado responsable. |

---

## Servicios Disponibles

| Servicio | Descripcion |
|----------|-------------|
| Corte de Pelo | Cortes personalizados segun la raza |
| Bano Completo | Productos premium para pelaje y piel |
| Corte de Uñas | Mantenimiento de unas |
| Limpieza de Oidos | Prevencion de infecciones |
| Limpieza Dental | Higiene bucal |
| Spa y Relax | Masajes y aromaterapia |

---

## Variables de Entorno

| Variable | Default | Descripcion |
|----------|---------|-------------|
| `PORT` | `3000` | Puerto del servidor |

---

## Licencia

ISC
# CleanPets-landing-page
