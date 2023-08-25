## 1. Controladores:
     - Evita print o salidas visuales directas en los controladores. Usa vistas y plantillas para la 
     presentación.
     - Limita la lógica de negocio en controladores. Mantén acciones de presentación en vistas y manipulación de datos en modelos.
     - Utiliza nombres descriptivos para métodos: procesar_datos, generar_reporte.

## 2. Modelos:
    - Utiliza relaciones de modelo para representar asociaciones entre entidades.
    - Nombra métodos en modelos de forma clara y descriptiva.

## 3. Vistas:
    - Extiende cada vista del layout principal para consistencia visual y reutilización.
    - Usa plantillas Blade para evitar duplicación y mantener estructura uniforme.

## 4. Rutas:
    - Asocia todas las rutas a controladores. Evita rutas sin controlador correspondiente.
    - Utiliza nombres descriptivos y coherentes para rutas, indicando el controlador.

## 5. Duplicidad de código:
   - Evita duplicación de código. Refactoriza funcionalidades similares.
   - Mantén dependencias actualizadas y seguridad en mente.

Estas reglas ayudarán a mantener un código organizado, legible y coherente en el desarrollo de SBGAMESHOP con Python y Django.