Esta guía establece los estándares de estilo de codificación para el desarrollo de SBGAMESHOP. El objetivo es mantener un código limpio, legible y coherente para mejorar la colaboración y la mantenibilidad del proyecto.

1.  **Convenciones Generales:**

     Utiliza espacios en lugar de tabulaciones para la indentación. Usa 4 espacios por nivel de indentación.
     Limita cada línea a 79 caracteres para mejorar la legibilidad.

2. **Nombres de Variables y Funciones:**

    Utiliza nombres significativos y descriptivos para variables, funciones, métodos y clases.
-     Usa snake_case para nombres de variables y funciones (ejemplo: user_list, calculate_cost).
-     Usa CamelCase para nombres de clases (ejemplo: ProductView, ShippingCart)
-     Usa camelCase para nombres de métodos (ejemplo: createOrder, addToCart).
-     Utiliza UpperCase para constantes (ejemplo: MAX_ITEMS, DB_CONNECTION).

3. **Indentación:**

    Mantén una indentación consistente en todo el código. Usa 4 espacios para cada nivel de indentación.

4. **Comentarios:**
     
     Utiliza comentarios para explicar partes del código que no sean obvias. 
     Mantén los comentarios actualizados.
     Escribe comentarios claros y concisos que expliquen la intención del código.
     
5. **Estructuras de Control:**
     
     Utiliza cuatro espacios de indentación para estructuras de control (if, while, for, etc.).
     Usa paréntesis para agrupar condiciones en estructuras de control, incluso cuando no sean necesarios.

6. **Clases y Módulos:**

     Nombra las clases utilizando CamelCase (ejemplo: MaterialProcessor, DataAnalyzer).
     Usa módulos para agrupar clases y funciones relacionadas. 
     Mantén los módulos coherentes y enfocados en una funcionalidad específica.

7. **Manejo de Excepciones:**

     Utiliza excepciones de manera apropiada para manejar situaciones inesperadas o errores.
     Asegúrate de proporcionar mensajes de error claros y útiles en las excepciones.