## Escenarios de Prueba

Las pruebas de este proyecto fueron ejecutadas en consola utilizando el modo headless de Cypress. Este enfoque permite realizar pruebas de manera eficiente y automatizada sin la necesidad de una interfaz gráfica, lo cual optimiza los tiempos de ejecución y facilita la integración en un flujo de integración continua (CI/CD). Al correr las pruebas en modo headless, Cypress ejecuta todos los scripts de prueba directamente en la línea de comandos, brindando resultados detallados que incluyen estadísticas y registros de errores, lo que asegura una verificación precisa del funcionamiento de la aplicación. [ver Video](https://drive.google.com/file/d/1treTSoUKNSvD1tuVsUgKA3bv0-OBJD5P/view?usp=drive_link)

|#| Funcionalidad | Escenario | Kraken | Cypress |
|--------|--------|--------|---------|-------------|
|1| Registro | Registro  sin data | | [video](https://drive.google.com/file/d/1dh2FYs-3XWkKkZU1R8D4qPW3Qgy_2_YG/view?usp=drive_link)|
|2|  Registro | Registro  sin el Site Title | | [video](https://drive.google.com/file/d/10geWr24_XNb5wTzvFvKyQj7oykN3WwyU/view?usp=drive_link)|
|3|  Registro | Registro  sin el Full Name | | [video](https://drive.google.com/file/d/19PcxwDzLM9tLldoak7yOv_l9pLsd38gN/view?usp=drive_link)|
|4|  Registro | Registro sin el Email | | [video](https://drive.google.com/file/d/1vVR9GBsaYJM7Wj0EPd8qctPJas5e_FwZ/view?usp=drive_link)|
|5|  Registro | Registro  con el Email inválido | | [video](https://drive.google.com/file/d/1QsmjORNKHAmntwuh63JknF2LioY0YmtC/view?usp=drive_link)|
|6|  Registro | Registro  con el password inválido | | [video](https://drive.google.com/file/d/1EGienySMCl-t_B4-1xsfloK2bfWEem3P/view?usp=drive_link)|
|7|  Registro | Registro  con el password inseguro | | [video](https://drive.google.com/file/d/1vEcYRgRSFVM_SfZbQzAHFxDZbAKOYq5B/view?usp=drive_link)|
|8|  Registro | Registro  válido | | [video](https://drive.google.com/file/d/1kq5r4xgHdNVw1ypUDJeS9CQTKd8n65Mm/view?usp=drive_link)|
|9| Login| Login y Logout | | [video](https://drive.google.com/file/d/1cBWWuK-zUdNkkTsD_UB-u05HO5x-jGsF/view?usp=drive_link)|
|10| Login| Login sin Password | | [video](https://drive.google.com/file/d/1PAIoN9YWtKxKunlCJiwDi1ihP3PxJ1uF/view?usp=drive_link)|
|11| Login| Login sin usuario | | [video](https://drive.google.com/file/d/1dV8RuSt4TfRacs8nHW2WHXp4t2NTJy0I/view?usp=drive_link)|
|12| Login| Login con credenciales erroneas | | [video](https://drive.google.com/file/d/1A9DtVL5j1_120z7FOh7Fv_LfPVi5p-Y4/view?usp=drive_link)|
|13|Login| Login válido | | [video](https://drive.google.com/file/d/1AaQInnZtKawxbTY23mgmO4GtEIvsh_uM/view?usp=drive_link)|
|14| Cambio Password|Contraseña antigua equivocada | | [video](https://drive.google.com/file/d/1YizykrZNTbVVBR5JKFtgEXBSCuZZh0_j/view?usp=drive_link)|
|15| Cambio Password| Contraseñas nuevas no coinciden | | [video](https://drive.google.com/file/d/10epXjNiscBMzAGynm-TFH1s9t_VgNxr0/view?usp=drive_link)|
|16| Cambio Password| Cambio Exitoso | | [video](https://drive.google.com/file/d/1MpzJpWM4D3D9GthszWbJuT6Q3VEJ0fqy/view?usp=drive_link)|
|17| Cambio Titulo y Descripción| Cambio Exitoso | | [video](https://drive.google.com/file/d/1GW367njB04ySB9v_E73AWPI-Gt1qJn-8/view?usp=drive_link)|
|18| Cambio Privacidad| Cambio Exitoso | | [video](https://drive.google.com/file/d/1AMo6W7qUxdLQypC0QD6cx4ZYktgJ1Hx9/view?usp=drive_link)|
|19| Cambio Privacidad| Contraseña equivocada| | [video](https://drive.google.com/file/d/1B1cFl6TcoY0GMq-d-EPjN8NHp_JLzloo/view?usp=drive_link)|
|20| Cambio Metadata|  Cambio Exitoso | | [video](https://drive.google.com/file/d/1O2nVf1v7YGLrSqIuqOq5bZguuGcBu-A-/view?usp=drive_link)|
|21| Cambio X Card|  Cambio Exitoso | | [video](https://drive.google.com/file/d/11zRu1maRH6b8yKb809pqZnhTF7vuVojH/view?usp=drive_link)|
|22| Cambio Facebook Card| Cambio Exitoso | | [video](https://drive.google.com/file/d/15cvQeoUKcuKGN2CzPxFSK6ZM7vLXyjBr/view?usp=drive_link)|