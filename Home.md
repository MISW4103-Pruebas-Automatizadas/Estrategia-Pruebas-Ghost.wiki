## Escenarios de Prueba

Las pruebas de este proyecto fueron ejecutadas en consola utilizando el modo headless de Cypress. Este enfoque permite realizar pruebas de manera eficiente y automatizada sin la necesidad de una interfaz gráfica, lo cual optimiza los tiempos de ejecución y facilita la integración en un flujo de integración continua (CI/CD). Al correr las pruebas en modo headless, Cypress ejecuta todos los scripts de prueba directamente en la línea de comandos, brindando resultados detallados que incluyen estadísticas y registros de errores, lo que asegura una verificación precisa del funcionamiento de la aplicación. [ver Video](https://drive.google.com/file/d/1treTSoUKNSvD1tuVsUgKA3bv0-OBJD5P/view?usp=drive_link)

|ID| Funcionalidad | Escenario | Kraken | Cypress |
|--------|--------|--------|---------|-------------|
|ESC001| Registro | Registro  sin data | | [video](https://drive.google.com/file/d/1dh2FYs-3XWkKkZU1R8D4qPW3Qgy_2_YG/view?usp=drive_link)|
|ESC002|  Registro | Registro  sin el Site Title | | [video](https://drive.google.com/file/d/10geWr24_XNb5wTzvFvKyQj7oykN3WwyU/view?usp=drive_link)|
|ESC003|  Registro | Registro  sin el Full Name | | [video](https://drive.google.com/file/d/19PcxwDzLM9tLldoak7yOv_l9pLsd38gN/view?usp=drive_link)|
|ESC004|  Registro | Registro sin el Email | | [video](https://drive.google.com/file/d/1vVR9GBsaYJM7Wj0EPd8qctPJas5e_FwZ/view?usp=drive_link)|
|ESC005|  Registro | Registro  con el Email inválido | | [video](https://drive.google.com/file/d/1QsmjORNKHAmntwuh63JknF2LioY0YmtC/view?usp=drive_link)|
|ESC006|  Registro | Registro  con el password inválido | | [video](https://drive.google.com/file/d/1EGienySMCl-t_B4-1xsfloK2bfWEem3P/view?usp=drive_link)|
|ESC007|  Registro | Registro  con el password inseguro | | [video](https://drive.google.com/file/d/1vEcYRgRSFVM_SfZbQzAHFxDZbAKOYq5B/view?usp=drive_link)|
|ESC008|  Registro | Registro  válido | | [video](https://drive.google.com/file/d/1kq5r4xgHdNVw1ypUDJeS9CQTKd8n65Mm/view?usp=drive_link)|
|ESC009| Login| Login y Logout | | [video](https://drive.google.com/file/d/1cBWWuK-zUdNkkTsD_UB-u05HO5x-jGsF/view?usp=drive_link)|
|ESC010| Login| Login sin Password | | [video](https://drive.google.com/file/d/1PAIoN9YWtKxKunlCJiwDi1ihP3PxJ1uF/view?usp=drive_link)|
|ESC011| Login| Login sin usuario | | [video](https://drive.google.com/file/d/1dV8RuSt4TfRacs8nHW2WHXp4t2NTJy0I/view?usp=drive_link)|
|ESC012| Login| Login con credenciales erroneas | | [video](https://drive.google.com/file/d/1A9DtVL5j1_120z7FOh7Fv_LfPVi5p-Y4/view?usp=drive_link)|
|ESC013|Login| Login válido | | [video](https://drive.google.com/file/d/1AaQInnZtKawxbTY23mgmO4GtEIvsh_uM/view?usp=drive_link)|
|ESC014| Cambio Password|Contraseña antigua equivocada | | [video](https://drive.google.com/file/d/1YizykrZNTbVVBR5JKFtgEXBSCuZZh0_j/view?usp=drive_link)|
|ESC015| Cambio Password| Contraseñas nuevas no coinciden | | [video](https://drive.google.com/file/d/10epXjNiscBMzAGynm-TFH1s9t_VgNxr0/view?usp=drive_link)|
|ESC016| Cambio Password| Cambio Exitoso | | [video](https://drive.google.com/file/d/1MpzJpWM4D3D9GthszWbJuT6Q3VEJ0fqy/view?usp=drive_link)|
|ESC017| Cambio Titulo y Descripción| Cambio Exitoso | | [video](https://drive.google.com/file/d/1GW367njB04ySB9v_E73AWPI-Gt1qJn-8/view?usp=drive_link)|
|ESC018| Cambio Privacidad| Cambio Exitoso | | [video](https://drive.google.com/file/d/1AMo6W7qUxdLQypC0QD6cx4ZYktgJ1Hx9/view?usp=drive_link)|
|ESC019| Cambio Privacidad| Contraseña equivocada| | [video](https://drive.google.com/file/d/1B1cFl6TcoY0GMq-d-EPjN8NHp_JLzloo/view?usp=drive_link)|
|ESC020| Cambio Metadata|  Cambio Exitoso | | [video](https://drive.google.com/file/d/1O2nVf1v7YGLrSqIuqOq5bZguuGcBu-A-/view?usp=drive_link)|
|ESC021| Cambio X Card|  Cambio Exitoso | | [video](https://drive.google.com/file/d/11zRu1maRH6b8yKb809pqZnhTF7vuVojH/view?usp=drive_link)|
|ESC022| Cambio Facebook Card| Cambio Exitoso | | [video](https://drive.google.com/file/d/15cvQeoUKcuKGN2CzPxFSK6ZM7vLXyjBr/view?usp=drive_link)|
|--------|--------|--------|---------|-------------|

## Comparativa

En esta entrega presentamos una comparación detallada entre Cypress y Kraken, dos herramientas de pruebas end-to-end, destacando sus principales ventajas y desventajas en distintos contextos de uso. 

La instalación de Cypress es sencilla y requiere pocos pasos, lo que permite comenzar a escribir pruebas casi de inmediato. Además, Cypress emplea una notación similar a jQuery para manipular el DOM, facilitando su uso a quienes ya tienen experiencia en JavaScript. Con comandos intuitivos como .get() o .contains(), es posible interactuar rápidamente con los elementos de la página, lo cual agiliza el desarrollo y la ejecución de las pruebas. Otra ventaja destacable es su capacidad de inspeccionar cada paso en la ejecución de las pruebas, brindando una forma eficiente de depurar y verificar el comportamiento de la aplicación.

Kraken, por otro lado, es una herramienta diseñada para escenarios de pruebas más complejos, siendo especialmente útil en aplicaciones que requieren ejecución en diferentes plataformas y múltiples idiomas. Esta herramienta permite configurar pruebas específicas para cada plataforma, lo que le da flexibilidad en entornos multiplataforma y multilingües. Sin embargo, Kraken tiene una instalación mucho más pesada y compleja en comparación con Cypress. Esta configuración requiere varios pasos adicionales y más recursos de infraestructura, lo cual incrementa la complejidad para los equipos de QA. Aunque esto puede ser un desafío, Kraken es ideal para proyectos que necesitan una personalización avanzada en sus pruebas y una cobertura en diferentes dispositivos.

|#| Funcionalidad | Kraken | Cypress |
|-|---------------|--------|---------|
|1|Complejidad de instalación (1-5)|5|3|
|2|Tecnología|Orientado a comportamiento (Behavioral)|Orientado al DOM (Component)|
|||Los Tests se escriben describiendo etapas de un escenario, soportados por funcionalidades escritas en JS|Los Tests se escriban emplendo un subconjunto de instrucciones en código javascript|
|3|Robustez|Herramienta más robusta para la creación de pruebas muy elaboradas para diferentes plataformas y dispositivos|Herramienta más versatil y fácl de implentar orientada específicamente para renderizadores HTML es decir para navegadores en diferentes dispocisiones de configuración|

En conclusión, Cypress resulta una excelente opción para pruebas rápidas y eficientes en aplicaciones web, ya que su facilidad de uso y rápida integración lo hacen una herramienta accesible y ágil. En cambio, Kraken es una herramienta poderosa y flexible que se adapta bien a proyectos complejos en los que se necesite compatibilidad multiplataforma y multilingüe, aunque su configuración puede resultar desafiante y requiere de más esfuerzo. La elección entre Cypress y Kraken depende en última instancia, de las necesidades específicas del proyecto y de los recursos disponibles para el equipo de pruebas. En cualquier caso es necesario tener un conocimiento técnico importante en el manejo de la tecnología javascript para la creación de las pruebas y más aún para la preparación de las herramientas que permiten el diseño e implantación de pruebas automatizadas eficientes.