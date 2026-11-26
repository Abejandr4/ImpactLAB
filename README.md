# ImpactLAB

**Simulador de impactos de asteroides y análisis de riesgo localizado para Puebla.**

Ecosistema web interactivo de divulgación científica para niñas y niños de 9 a 12 años. Transforma datos astronómicos de la NASA en un análisis de riesgo a nivel de manzana, bajo el paradigma del aprendizaje situado y el aprendizaje basado en indagación.

Proyecto desarrollado para **Infomatrix Puebla y Nacional México 2026** · Universidad de las Américas Puebla · ID 37749.

## Funcionalidades

### 🛰️ Órbitas
- Visualización 3D interactiva de 28 asteroides (los 25 de mayor diámetro unidos a los 25 más masivos).
- Datos en tiempo real de la API Small-Body Database / CNEOS de la NASA.
- Panel de control para cambiar colores y ocultar órbitas de asteroides y planetas.

### 💥 Simulador de impacto y defensa planetaria
- **Configura:** ubica el impacto en un mapa de Puebla y personaliza tipo, densidad, tamaño, velocidad y ángulo del asteroide.
- **Calcula:** motor físico basado en Collins, Melosh y Marcus (2005) que estima energía liberada, cráter, sismicidad, onda de choque, eyecta y radiación térmica.
- **Cruza:** intersecta los efectos con los microdatos del Marco Geoestadístico 2020 del INEGI para estimar víctimas y viviendas afectadas por manzana.
- **Vulnerabilidad:** modelos de Rumpf, Lewis y Atkinson (2017), con el escenario *expected* como referencia para Puebla y los escenarios *best* y *worst* como rango de incertidumbre. Los efectos se combinan sin sumarse.
- **Defensa planetaria:** seis estrategias de mitigación (impacto cinético, tractor de gravedad, ablación láser, explosión nuclear, efecto Yarkovsky y vela solar) con reporte de misión (exitosa, parcial o fallida).

### 🔭 Explora (indagación profunda)
- Cinco temas: ¿Qué son los asteroides?, ¿Qué son los NEOs?, Detección y seguimiento, Historia de los asteroides y Ciencia y defensa planetaria.
- Contenido interactivo, juegos y línea del tiempo, con un quiz de tres reactivos por tema.
- Sistema de progreso gamificado con estrellas y confeti.

## 📊 Resultados educativos
Diseño cuasi-experimental pre-test/post-test con **106 estudiantes** de 3.° a 5.° de primaria en Puebla (piloto n=38 en escuela privada; validación n=68 en escuela pública):

- Vocación STEM: mejora significativa (p < 0.001 en ambas aplicaciones).
- Autoeficacia y pertenencia STEM: p = 0.009.
- Aceptación tecnológica: 4.35/5. Alfabetización en riesgo: 4.17/5.
- Efecto equitativo entre niñas y niños (d de Cohen = 0.01).

## 🧰 Tecnologías
React · Vite · JavaScript · Tailwind CSS · React Router · Leaflet · Motion / Framer Motion · Turf.js · canvas-confetti · Lucide · React Icons · QGIS (procesamiento del INEGI).

## 🚀 Ejecución local
```bash
cd neoSphere
npm install
npm run dev
```

## 👩‍🔬 Equipo
- Alejandra Valentina Cruz Ruiz
- María Valentina García Hernández
- Myrahis Yurizahan Sanluis Cerezo
- **Mentora:** Milagros Zeballos Rebaza

## 🤖 Declaración de uso de IA
Se utilizó IA generativa (Claude, de Anthropic) como apoyo para redactar la presentación y este README. El diseño del modelo científico, el taller y los resultados del estudio son del equipo, que revisó y validó todo el contenido.

## 🙏 Referencias principales
Collins, Melosh y Marcus (2005) · Rumpf, Lewis y Atkinson (2017) · Morais et al. (2022) · NASA JPL Small-Body Database · INEGI, Marco Geoestadístico 2020.

---

## 📦 Dependencias instaladas

hackathon Nasa
installed:

tailwind: 
https://tailwindcss.com/
npm install tailwindcss @tailwindcss/vite

DomeGallery: 
https://reactbits.dev/components/dome-gallery 
npm install @use-gesture/react

Particles:
https://reactbits.dev/backgrounds/particles 
npm install ogl

leaflet: 
https://leafletjs.com/ 
npm install leaflet

router-dom: 
https://reactrouter.com/home 
npm install react-router-dom

framer motion 
https://www.npmjs.com/package/framer-motion 
npm install framer-motion

confetti effect
https://www.npmjs.com/package/react-confetti
npm install react-confetti
npm install canvas-confett

point in map
https://www.npmjs.com/package/@turf/boolean-point-in-polygon
npm install @turf/boolean-point-in-polygon @turf/helpers

biblioteca de íconos
https://www.npmjs.com/package/lucide-react
npm install lucide-react

aceternity UI
https://ui.aceternity.com/components/hover-border-gradient 
npm i motion clsx tailwind-merge

React icons
https://react-icons.github.io/react-icons/
npm install react-icons --save

proyect in vite+ javascript

READ.me complementado con Sonet 5.5
