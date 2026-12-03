🎛️ Propuesta de Mejora y Plan de Trabajo — Controlador Físico Musical y Ecosistema Android

Este repositorio documenta la propuesta de evolución a nivel de producción para el Controlador Físico Musical (Entrega N° 5 — Unidad 2: Interfaces Físicas), proyectando su paso desde un prototipo de aula basado en Arduino y PLA hacia un ecosistema móvil en Android con aprendizaje musical gamificado y retroalimentación háptica.

🎯 Objetivos de la Mejora

Superar las limitaciones físicas y de conectividad del prototipo actual: Eliminar la dependencia obligatoria del cable USB conectado a un computador y optimizar el espacio interno de la carcasa.

Transformar la experiencia en una herramienta de aprendizaje musical: Evolucionar desde una dinámica de relajación por asociación de color hacia un sistema progresivo de lectura en pentagrama, memoria melódica y reconocimiento tímbrico.

Ampliar la accesibilidad y escalabilidad: Aprovechar el alcance de dispositivos Android como plataforma principal y concebir el controlador físico inalámbrico como un accesorio ergonómico complementario.

💡 Síntesis Conceptual y Propuesta de Rediseño

1. Diagnóstico Crítico del Prototipo Actual (Entrega N° 5)

Manufactura y espacio interno: La carcasa impresa en PLA presenta un volumen que no optimiza del todo el espacio interior y utiliza un cableado interno que dificulta el ensamblaje repetitivo y la compactación.

Ergonomía y dependencia de PC: El formato no resulta lo suficientemente ergonómico ni compacto para adaptarse cómodamente a la mano, y exige conexión física por cable a un computador.

Profundidad lúdica y feedback: Carece de respuesta háptica (vibración) al interactuar con las notas/objetos, niveles de dificultad progresivos, música temática y mecánicas de aprendizaje musical estructurado.

2. Rediseño Propuesto a Nivel Producción

Hardware inalámbrico y háptico: Migración a una placa compacta con conectividad inalámbrica (Bluetooth / ESP32), diseño de PCB dedicada para reducir el cableado interno e incorporación de un motor de vibración háptica al interactuar o acertar.

Ergonomía y manufactura: Rediseño de la carcasa en Rhinoceros 3D con dimensiones compactas para la mano, uniones limpias y selección de botones y potenciómetro más cómodos para el usuario.

Aplicación móvil en Android (juego de relajación y aprendizaje musical):

Aprendizaje por canciones y frases acumulativas: Selección de canciones divididas en frases o secciones (por ejemplo, partes del coro), evitando repetir exactamente la misma pregunta de forma monótona y acumulando partes progresivamente.

Subpantalla en pentagrama sin etiqueta escrita: En los momentos de desafío, se abre una subpantalla donde no aparece el nombre escrito de la nota; el usuario sube o baja en el pentagrama usando el potenciómetro para igualar el tono escuchado y selecciona el nombre de la nota correspondiente (Do, Re, Mi, Si♭, etc.).

Progresión tímbrica y recompensas con estrellitas: Al avanzar y acertar se ganan estrellitas para desbloquear personajes (que aportan cambios estéticos y ayudas/chances extra) y nuevos instrumentos (partiendo por un timbre claro como el piano para pasar luego a instrumentos con timbres más complejos y desafiantes para el oído).

🛠️ Tecnologías y Herramientas Proyectadas

Hardware y Electrónica: Microcontrolador con Bluetooth (ESP32), potenciómetro, pulsador, motor de vibración háptica, PCB y fabricación en FabLab.

Modelado 3D y Fabricación: Rhinoceros 3D, impresión 3D / manufactura de carcasa ergonómica.

Software y Audio: Aplicación móvil para Android, síntesis/muestras de audio por instrumento y diseño de experiencia interactiva.

🗓️ Plan de Trabajo Detallado (6 Semanas)

Etapa

Tiempo

Actividades Clave

Entregables

Recursos

1. Electrónica y Conectividad

Semanas 1 – 2

Migración a placa con Bluetooth, integración de vibración háptica y diseño de PCB compacta.

Esquema eléctrico, PCB/prototipo inalámbrico y pruebas de respuesta.

Microcontrolador BLE, actuador háptico, software de PCB, insumos electrónicos.

2. Rediseño Ergonómico y Manufactura

Semanas 3 – 4

Rediseño de carcasa compacta y ergonómica, selección de controles cómodos y fabricación de piezas.

Modelos 3D, planos/archivos de fabricación y carcasa ensamblada.

Rhinoceros 3D, FabLab, materiales de impresión/manufactura.

3. Desarrollo App Android y Mecánica Musical

Semana 5

Implementación de niveles de dificultad, música temática, frases acumulativas, subpantalla de pentagrama, estrellitas, personajes e instrumentos.

Build funcional en Android con mecánicas de aprendizaje y recompensas.

Entorno de desarrollo Android, audios/instrumentos, dispositivo móvil.

4. Pruebas de Usuario y Validación

Semana 6

Testeo con usuarios reales para evaluar ergonomía, comodidad, claridad de las frases/pentagrama y experiencia de relajación.

Registro de pruebas, hallazgos de usabilidad y versión refinada.

Prototipo funcional, pauta de testeo y usuarios de prueba.

🔄 Documentación del Proceso y Evidencia Visual

Este repositorio reúne la lámina interactiva de Propuesta de Mejora y Plan de Trabajo (propuesta_mejora.html), donde se articulan el diagnóstico crítico, la propuesta de rediseño y el plan de trabajo por etapas para la defensa oral del examen final.

🚀 Instrucciones de Ejecución

Clona o descarga este repositorio en tu equipo.

Abre propuesta_mejora.html en cualquier navegador web moderno (Chrome, Edge, Firefox).

Utiliza las pestañas superiores (Vista Completa, 1. Diagnóstico Crítico, 2. Propuesta de Rediseño, 3. Plan de Trabajo) para navegar entre los apartados durante la presentación.

Autora: Florencia Andrea Bichon Pino

Asignatura: Taller de Diseño de Interfaces — Examen Final (Diciembre 2026)
