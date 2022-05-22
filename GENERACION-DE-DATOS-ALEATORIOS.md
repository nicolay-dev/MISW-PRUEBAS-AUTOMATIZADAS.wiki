# I - POOL DE DATOS APRIORI
## Las pruebas realizadas con este método se encuentran definidas en la carpeta **GhostCypress Apriori**

Para la generación de datos apriori se tienen dos pool de datos. 

- El primer pool de datos es el utilizado como variables de entornos, donde se toman especialmente los datos que son comunes a todas las pruebas como son  la baseUrl, el username y password, el Name de la aplicación y la url de la página de ghost. Estos datos se encuentran en el cypress.json y son importantes para el ingreso exitoso a la aplicación. Son totalmente estáticos. 

- El segundo pool de datos apriori se encuentra en la carpeta cypress/fixture, un archivo llamado apriori.json, donde se definió un arreglo de 5 JSON, estos datos fueron generados automáticamente con ayuda de la herramienta faker, llamando a una función que permitiera la creación por una única vez del archivo que se encuentra en la carpeta con un seed definido de 153 antes de realizar todas las pruebas de la carpeta integrations. 
Para usar los datos en cada Beforeeach se llama extrae la información del archivo y se asigna a la variable data, para ser usada en cada escenario.  


# II - POOL DE DATOS PSEUDO ALEATORIO DINÁMICO
## Las pruebas realizadas con este método se encuentran definidas en la carpeta **GhostCypress SeudoDinamico**

- Este pool se genera al inicio de cada prueba, su generación se encuentra definida en el archivo que se encuentra en la carpeta cypress/support/ con el nombre command.js. 
En la misma se definió un nuevo comando de cypress llamado "generateFixture", este comando es llamado en el before each de cada una de las pruebas pseudodinamico durante la ejecución de las mismas, por tanto el pool de datos cambia al inicio del runtime de cada prueba. 
La función genera un seed aleatorio cada vez que es ejecutada, este seed es para poder llevar control de la generación aleatoria y poder reproducir errores en caso de encontrarlos. Luego genera un arreglo de 20 json cada uno construido por medio de la herramienta faker, por lo tanto genera datos aleatorios. Este archivo de json lo coloca en la carpeta cypress/fixture en un archivo llamado seudoDinamico.json. 
Luego de la generación del archivo se llama al archivo y se asigna a la variable data. 
Durante cada grupo de escenario se generó un dato aleatorio entre 1 al 20 llamado **sample** para tomar aleatoriamente uno de los json que se encuentra en el archivo generado al inicio del runtime. 
Tanto el sample como el seed son mostrados en runtime, sea como título o como console.log, para poder reproducir el escenario en caso de encontrar algún error en la prueba. 


# III - ESCENARIO ALEATORIO.  

## Las pruebas realizadas con este método se encuentran definidas en la carpeta **GhostCypress Escenario Aleatorio**

- Para la ejecución de este método se utiliza la herramienta faker en runtime por cada uno de los escenarios, no se utiliza pool de datos así que solo se llama la función de faker para generar el dato que es necesitado durante la prueba. Para tener control sobre la varible generada, el dato es asignado a una variable que es usada en el escenario según necesidad. 
