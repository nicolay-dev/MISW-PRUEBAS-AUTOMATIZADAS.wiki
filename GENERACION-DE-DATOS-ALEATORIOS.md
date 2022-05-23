# I - POOL DE DATOS APRIORI
## Las pruebas realizadas con este método se encuentran definidas en la carpeta **GhostCypress Apriori**

Para la generación de datos apriori se tienen dos pool de datos. 

- El primer pool de datos es el utilizado como variables de entornos, donde se toman especialmente los datos que son comunes a todas las pruebas como son  la baseUrl, el username y password, el Name de la aplicación y la url de la página de ghost. Estos datos se encuentran en el cypress.json y son importantes para el ingreso exitoso a la aplicación. Son totalmente estáticos. 
  > Dentro de los escenarios para hacer uso de este pool, se llama con `Cypress.env('poolData01');`

- El segundo pool de datos apriori se encuentra en la carpeta cypress/fixture, un archivo llamado apriori.json, donde se definió un arreglo de 5 JSON, estos datos fueron generados automáticamente con ayuda de la herramienta **faker**, llamando a una función que permitiera su creación por una única vez  con un seed definido de 153. 
   > Dentro de cada escenario para hacer uso de este pool de datos en cada Beforeeach se utiliza la siguiente función para extraer la información del archivo apriori.json y se asigna a la variable data, para ser usada dentro de la prueba.
` cy.fixture('apriori').then(function (data) {`
      `this.data = data`
  `})`


# II - POOL DE DATOS PSEUDO ALEATORIO DINÁMICO
## Las pruebas realizadas con este método se encuentran definidas en la carpeta **GhostCypress SeudoDinamico**

- Este pool se genera al inicio de cada prueba, la función de generación se encuentra definida en el archivo que se encuentra en la carpeta cypress/support/ con el nombre command.js. 
En la misma se definió un nuevo comando de cypress llamado "generateFixture" con una función para generar el pool de datos. 
> La función empieza generando un seed aleatorio cada vez que es ejecutada, este seed es para poder llevar control de los datos utilizados y facilitar la replicabilidad de errores en caso de encontrarlos. Luego genera un arreglo de 20, cada uno construido por medio de la herramienta **faker**, por lo tanto genera datos aleatorios. Luego la función escribe sobre el archivo json que se encuentra en la carpeta cypress/fixture en un archivo llamado seudoDinamico.json. 

> Dentro de cada escenario. En el BeforeEach de cada prueba se llama al comando  `cy.generateFixture() ` generando al inicio del runtime el pool de datos a utilizar en la prueba especifica. Por tanto el pool de datos cambia al inicio del runtime de cada prueba. Luego de la generación del archivo se llama al archivo y se asigna a la variable data por medio del llamado `cy.fixture('seudoDinamico').then(function (data) {`
              `this.data = data`
          `})`

> Durante cada grupo de escenario se generó un dato aleatorio entre 1 al 20 llamado **sample** para tomar aleatoriamente uno de los json que se encuentra en el archivo generado al inicio del runtime. Tanto el sample como el seed son mostrados en runtime, sea como título o como console.log, para poder reproducir el escenario en caso de encontrar algún error en la prueba. 


# III - ESCENARIO ALEATORIO.  

## Las pruebas realizadas con este método se encuentran definidas en la carpeta **GhostCypress Escenario Aleatorio**

- Para la ejecución de este método se utiliza la herramienta **faker** en runtime por cada uno de los escenarios, no se utiliza pool de datos así que solo se llama la función de faker para generar el dato que es necesitado durante la prueba. Para tener control sobre la varible generada, el dato es asignado a una variable que es usada en el escenario según necesidad. 

# DEFINICIÓN DE ORÁCULOS PARA CADA UNO DE LOS ESCENARIOS 

- En el siguiente archivo de excel se encuentra la definición de los oráculos de cada uno de los escenarios: [Oráculos](https://uniandes-my.sharepoint.com/:x:/g/personal/y_joyag_uniandes_edu_co/EdxOwiq_HCVAuQo72P9U4hQBNLp8wZ-urJWu3kVzpwGmFg?e=EgGqjz)

- Tener en cuenta que las pruebas que no pasen, es porque están relacionadas a un ISSUE que ha sido debidamente reportado en este repositorio. 