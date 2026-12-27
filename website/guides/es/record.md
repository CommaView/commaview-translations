---
title: "Crear un clip de un viaje"
description: "Cuando estaciones, elige un tramo del vídeo que conserva el comma y recórtalo en el teléfono."
topic: recordings
order: 1
kind: walkthrough
lede: "Cuando estaciones, elige un tramo del vídeo que conserva el comma y recórtalo en el teléfono. Puedes hacerlo aunque no hayas grabado una [copia en vivo](/es/guides/live-copy)."
parked: true
updated: 2026-12-26
steps:
  - id: choose
    title: "Viajes"
    body: "Estaciona primero. Mantén el comma encendido y el teléfono vinculado en la misma red. Abre **Viajes**."
    screen: drives-list
  - id: start
    title: "Buscar el viaje"
    body: "Elige el viaje por fecha y hora. Arrastra el dedo por la línea de tiempo para ver la vista previa."
    screen: drive-editor
  - id: recording
    title: "Usar un momento guardado"
    body: "Un pasajero puede tocar dos veces el vídeo en [Live View](/es/guides/live-view#step-controls) para marcar un momento. Cuando estaciones, toca un momento marcado como **Guardado** en el viaje para crear un clip a su alrededor."
    screen: phone-live-view-save-moment
  - id: make-replay
    title: "Ajustar el inicio y el final"
    body: "¿No hay momentos? Ve a la escena y toca **Nuevo clip en …**. Arrastra los controles de ambos extremos de la selección. Para incluir el HUD, elige como máximo 10 minutos."
    screen: clip-trim
  - id: export
    title: "Exportar"
    body: "Si falta el registro, exporta solo el vídeo de carretera si sigue disponible. Toca **Exportar 1 clip**. **Imagen** → Con el HUD / Solo vídeo de carretera\n\n**Archivos** → Un archivo por clip / Todos en un archivo\n\nUnidos con el HUD, los clips pueden venir de 12 minutos del viaje como máximo. Expórtalos en un archivo por clip o elige solo vídeo de carretera.\n\nPara empezar, toca **Exportar**."
    warn: "Un clip con HUD puede mostrar el interior del coche. Si aparece **Cámara del conductor**, hereda el ajuste de Live View. Desactívala antes de exportar para excluir el interior."
    screen: clip-export
  - id: watch
    title: "Clips"
    body: "Al terminar, abre **Viajes › Clips** y toca el vídeo. [Compartir el clip](/es/guides/export-share#step-actions)"
    screen: drives-clips
check: "Se reproduce el tramo que elegiste."
fixes:
  - q: "Aún no hay viajes"
    a: "Si un filtro oculta el viaje, toca **Mostrar todos los viajes**. Comprueba la conexión y actualiza CommaView en el comma si se te pide."
related: [export-share, live-copy, live-view]
---
