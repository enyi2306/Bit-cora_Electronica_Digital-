

##Diagrama de Flujo



```mermaid
flowchart TD
    A["Encender el sistema y preparar cámara, fuentes y pantalla CRT"] --> B["Mirar lo que capta la Handycam"]
    B --> C{"¿Hay alguien frente a la cámara?"}

    C -->|"Sí"| D["Mostrar el video en vivo en toda la pantalla CRT"]
    D --> E{"¿Se ve bien un rostro?"}
    E -->|"Sí"| F["Tapar los ojos con una franja negra y poner 'SOY' cambiando de tipografía"]
    E -->|"No, pero se nota el cuerpo"| G["Poner la franja negra con 'SOY' en la zona superior del cuerpo"]
    E -->|"No hay detección clara"| H["Dejar el video limpio sin franja"]
    F --> I["Superponer datos de cámara (CAM 01, fecha, hora y luz de grabación)"]
    G --> I
    H --> I
    I --> B

    C -->|"No (y ya pasó el tiempo de espera)"| J{"Se pasa a modo texto"}
    J --> K["Armar una mezcla nueva de frases, tamaños, colores y velocidades"]
    J --> L["Mover capas de texto en distintos idiomas sobre fondo negro"]

    L --> B
    K --> B
```