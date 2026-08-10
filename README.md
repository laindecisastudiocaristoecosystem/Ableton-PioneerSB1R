# 🎚️ Ableton Pioneer SB1R Script

Este repositorio contiene un **script optimizado** para integrar el controlador **Pioneer DDJ‑SB1R** con **Ableton Live** como superficie de control.  
La idea es convertir el SB1R en un controlador DAW completo, aprovechando la mayoría de sus botones, faders, jog wheels y pads.

---

## 📦 Instalación

1. Copiar la carpeta `PioneerSB1R` en:

~/Music/Ableton/User Remote Scripts

2. Reiniciar Ableton Live.
3. En *Preferencias → MIDI/Link*, seleccionar `PioneerSB1R` como superficie de control.
4. Activar **Track** y **Remote** en la entrada/salida MIDI del SB1R.

---

## 🎛️ Funciones implementadas (capa base)

- **Crossfader** → controla mezcla A/B.  
- **Faders de canal 1 y 2** → volumen independiente.  
- **Botones PFL** → alternan solo/pre‑escucha de cada canal.  
- **Botones LOAD** → disparan clips en cada pista.  
- **Botón central de búsqueda** → cambia la vista de Ableton (ejemplo: Session).  
- **Perillas FX superiores** → controlan parámetros de efectos en la primera pista.  
- **Botones junto al jog wheel** → búsqueda/looping o scratch FX.  

---

## 🔧 Próximos pasos

- Añadir **capa SHIFT avanzada** para funciones secundarias (FX dinámicos, navegación, loops).  
- Mapear jog wheels y pads completos para disparar clips y manipular audio.  
- Optimizar para múltiples controladores Pioneer (ej. SB1R + WeGO1).  

---

## 📊 Mapa MIDI de referencia

Consulta el archivo `docs/mapa_cc_midi.md` para ver los valores CC y notas que corresponden a cada control físico del SB1R.  
Verifica siempre con **MIDI Monitor** en macOS para confirmar los números reales.

---

## 🤝 Contribuciones

Este proyecto es abierto.  
- Si encuentras errores, abre un *Issue*.  
- Si quieres aportar mejoras, haz un *Pull Request*.  
- Documenta tus cambios para que otros puedan aprender y reutilizar.

---

## 📜 Licencia

Este repositorio se comparte bajo licencia MIT.  
Puedes usarlo, modificarlo y distribuirlo libremente, siempre citando la fuente.



