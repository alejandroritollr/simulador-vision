# Simulador de visión

Web app para móvil que usa la cámara trasera para simular en directo cómo ve una persona con una graduación concreta en cada ojo: miopía, hipermetropía, astigmatismo (con eje) y presbicia.

**Abrir:** https://alejandroritollr.github.io/simulador-vision/ (en Safari del iPhone; pide permiso de cámara).

## Uso
1. Indica la graduación de cada ojo (se guarda en el móvil).
2. Elige el modo: pantalla completa o visor 3D (un círculo por ojo, para gafas VR de móvil).
3. Pulsa **Simular**. Durante la simulación elige la distancia a la que miras (lejos, 1 m, 40 cm) y si quieres exagerar el efecto (×3, ×6).

## Modelo óptico
- Diámetro angular del desenfoque ≈ dioptrías × pupila (4 mm).
- Acomodación disponible = 2,5 D − adición.
- El astigmatismo alarga el desenfoque en el meridiano eje + 90°.

Todo está en `index.html` (WebGL, sin dependencias).
