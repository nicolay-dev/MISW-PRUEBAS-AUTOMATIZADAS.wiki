# Kraken 

| Ventajas | Desventajas|
| -------------- | ------------------------------------------------------ |
|Al hacer uso del la interfaz WebDriver, existe documentación que puede ser usada a la hora de plantear escenarios de pruebas y definir nuevos steps.|  El uso de algunas versiones de Node puede generar conflictos en la instalación o ejecución.  |
| Los archivos Features utilizan lenguaje Given When Then que es más legible para el usuario final o no técnico y que determinan el comportamiento de las pruebas. | Hay poca documentación en la página oficial para el uso específico en la herramienta, por lo que en ocasiones cuesta saber cómo hacer todas las implementaciones.   |
| Es multiplataforma porque puede ser usado para android y web. Aunque no utilizamos el dominio android sabemos que está disponible según la documentación | La presentación del error no es muy descriptiva, lo que en ocasiones cuesta trabajo el origen del error. Sumado a que no hay mucha información en la web sobre errores parecidos con el uso de la herramienta. |
| Permite interacción entre varios usuarios, lo que es una herramienta extra en el dominio de las pruebas, aunque no usamos esta funcionalidad sabemos que está disponible según tutorial y documentación.  | La instalación no es muy intuitiva y existe muchos problemas de configuración entre plataformas, no es muy compatible con window lo que lo hace una herramienta no muy ideal considerando que existen casi 1250millones de usuarios en window vs 350 millones en mac y 40 millones en linux (tomado de https://www.nitro-pc.es/blog/windows-vs-mac-vs-linux-2/) |

# Cypress

| Ventajas | Desventajas|
| -------------- | ------------------------------------------------------ |
|  Tiene una interfaz gráfica donde se muestran de forma inmediata las pruebas que se encuentren en la carpeta, es intutitiva y muy útil, que nos permite correr una o todas las pruebas a la vez.      |  Cypress solo permite un tab del navegador, encontramos que esto complica la ejecución de páginas que abran otros enlaces como ghost.   |
| Desde la interfaz gráfica cypress toma imágenes mientras los tests se están ejecutando. Y cuando colocas el mouse sobre el paso logras ver la historia de las pruebas, lo que permite hacer seguimiento a fallas fácilmente.  | Para sacar máximo provecho de la herramienta se deben tener altos conocimientos en Javascript.   |
| Cypress corre los tests en una pantalla interactiva que nos permite ver los comandos que se están ejecutando mientras se está testeando | Puede ser demorado desarrollar pruebas incluso para funcionalidades pequeñas. | Implementar el Page Object no fue tan intuitivo como en otras herramientas.  |
| Tiene documentación muy completa desde el sitio web y existe mucha información sobre su uso en distintos blogs y artículos lo que permite una mejor resolución en caso de errores en la implementación de prueba.  | Cuando se prueban páginas que tienen iframe en su interior, las pruebas son más complicadas para acceder a los elementos de dicho iframe. Es difícil llegar a ese selector.  |

# ResembleJS

| Ventajas | Desventajas|
| -------------- | ------------------------------------------------------ |
| Iguala la escala entre ambas imágenes, por lo que es una ayuda cuando se está colocando imagenes tomadas por distintos programas          | ResembleJS no genera un reporte automáticamente de la prueba, lo que lo hace un poco más difícil para generar y darle css al proyecto en html  |
| Permite definir como realizar la comparación entre ambas imagenes. Puede ser definiendo un umbral entre las imágenes o muy estricta. | La documentación oficial no ofrece una descripción de todas las funcionalidades, por lo que implementar puede tomar un esfuerzo adicional o no poder hacerlo |
| Entrega el resultado de comparación de diferencia entre las imagenes | Como no genera reporte es difícil estableces que falla en el resultado de las pruebas automáticamente, un humano debe intervenir y hacer el reporte. |



# BackstopJS 

| Ventajas | Desventajas|
| -------------- | ------------------------------------------------------ |
|  Puedes simular interacciones de usuarios usando scripts de Playwright o Puppeteer para las pruebas         |  Como el reporte es automático, no es fácil realizar tus propios reportes personalizados.      |
| Backstop genera un reporte html de manera automática.  | Backstop genera imagenes de la ejecución lo que puede aumentar el tamaño de la carpeta de prueba. |
| Es un package "standalone" puede ser ejecutado globalmente o localmente o directamente a una aplicación de node. | Dado que se basa en Puppeteer, la cual es una librería que permite automatizar los navegadores de Chrome únicamente.  |
| Permite el uso de múltiples archivos de configuración.  | |
| Permite ajustar el porcentaje de comparacion para aprobar o fallar la prueba | |