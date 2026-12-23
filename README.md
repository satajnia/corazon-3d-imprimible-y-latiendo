# 🫀 CardioLattice 3D — Corazón Humano en Malla Octet-Truss
🚀 [Ver en GitHub Pages](https://satajnia.github.io/corazon-3d-imprimible-y-latiendo/)<img width="503" height="26" alt="image" src="https://github.com/user-attachments/assets/4dff2a5c-4c75-4bc6-88a2-3b1417ddc2b0" />


Simulación interactiva en 3D de un corazón humano latiendo construido mediante una **estructura reticular espacial Octet-Truss** (celda cúbica centrada en las caras FCC con conectividad de 12 vecinos), con síntesis de sonido cardíaco en tiempo real (*Lub-Dub*), visualización de flujo sanguíneo y exportación directa a **STL** para impresión 3D.

## ✨ Características Principales
- **Arquitectura Octet-Truss Paramétrica**: Generación procedural de nodos y puntales formando octaedros y tetraedros de alta resistencia estructural y bajo peso.
- **Biomecánica Cardíaca (Sístole y Diástole)**: Contracción auricular y torsión sistólica ventricular sincronizadas con un monitor ECG en vivo.
- **Hemodinámica 3D**: Diferenciación cromática entre sangre oxigenada (rojo arterial) y desoxigenada (azul venoso) con flechas direccionales animadas.
- **Sonido Sintetizado (Web Audio API)**: Simulación acústica de los tonos cardíacos **S1 ("Lub")** y **S2 ("Dub")** sin archivos externos.
- **Listo para Impresión 3D (.STL)**: Exportador integrado de malla sólida manifold escalada en milímetros.

## 🖨️ Recomendaciones de Impresión 3D
- **Tecnología ideal**: Resina (SLA/DLP/MSLA) o FDM con boquilla de 0.4 mm.
- **Soportes**: Soportes tipo árbol (*Tree Supports*) tocando solo la placa de construcción.
- **Escala**: Exportado a ~125 mm de altura (ajustable en Cura / PrusaSlicer / Bambu Studio).

## 🚀 Despliegue en GitHub Pages
1. Sube el archivo `index.html` a la raíz de tu repositorio en GitHub.
2. Ve a **Settings > Pages** y selecciona la rama `main` / carpeta `root`.
3. ¡Listo! Tu simulación 3D funcionará directamente en el navegador sin dependencias de servidor.
