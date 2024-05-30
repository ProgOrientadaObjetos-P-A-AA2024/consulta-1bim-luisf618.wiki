
# Implementación de clases, objetos, constructores en Python
## Clases
Una clase en Python es una estructura de programación que permite definir un conjunto de métodos y atributos que describen un objeto o entidad. Las clases son un concepto fundamental en la programación orientada a objetos, que se utilizan para modelar entidades del mundo real o abstracto en un programa de computadora.

Una clase define una plantilla o molde para crear objetos, los cuales son instancias de esa clase. Los objetos creados a partir de una clase tienen las mismas propiedades y comportamientos definidos por la clase, pero pueden tener valores diferentes para los atributos que se definen en la clase.

En Python, una clase se define mediante la palabra clave «class», seguida del nombre de la clase y dos puntos (:) y luego el cuerpo de la clase. El cuerpo de la clase contiene definiciones de métodos y atributos, que pueden ser públicos o privados según su acceso.

Comparado con otros lenguajes de programación, el mecanismo de clases de Python agrega clases con un mínimo de nuevas sintaxis y semánticas.
## Objetos
Un objeto es una estructura de datos personalizada que contiene datos y código. Un objeto representa una instancia única de alguna entidad (a través de los valores de sus atributos) e interactúa con otros objetos (o consigo mismo) a través de sus métodos.

### Objetos clase
Los objetos clase soportan dos tipos de operaciones: hacer referencia a atributos e instanciación.

Para hacer referencia a atributos se usa la sintaxis estándar de todas las referencias a atributos en Python: objeto.nombre. Los nombres de atributo válidos son todos los nombres que estaban en el espacio de nombres de la clase cuando ésta se creó.
### Objetos Instancia
La única operación que es entendida por los objetos instancia es la referencia de atributos. Hay dos tipos de nombres de atributos válidos, atributos de datos y métodos.

Los atributos de datos se corresponden con las «variables de instancia» en Smalltalk, y con las «variables miembro» en C++. Los atributos de datos no necesitan ser declarados; tal como las variables locales son creados la primera vez que se les asigna algo.
## Constructores
Los constructores se utilizan para crear instancias sobre los objetos de una clase. La función de los constructores es asignar valores a los elementos de clase cuando se crea un objeto de esa misma clase. Cuando un objeto se crea en Python, se inicializa el python constructor con la siguiente instrucción: def _ _ init_ _ (self).

Se pueden identificar dos categorías de constructores: el constructor por defecto, que no admite la inclusión de argumentos adicionales, y el constructor parametrizado. En este último, el primer parámetro, que siempre es el objeto en sí (self), se proporciona automáticamente. Los demás parámetros son especificados por el usuario o el programador.

# Uso de estructuras de datos en lenguaje de programación Python
## Lists (listas)
Las listas en Python forman parte de lo que se conoce como estructuras de datos que nos ofrece Python (son un tipo de array). En otros lenguajes de programación, se los conoce como vectores.

Las listas, son una estructura de datos de vital importancia, pues son útiles para resolver múltiples problemas que nunca podríamos solucionar sin ellas. Las listas en Python son utilizadas para almacenar múltiples valores en una única variable. Esto puede parecer innecesario, pero en realidad resuelve muchos desafíos. Veamos.

En múltiples ocasiones es necesario almacenar gran cantidad de información en una variable y a menudo sucede que no conocemos con exactitud la cantidad de datos que debemos almacenar en ella. Sin embargo, sabemos que sí sería más de uno, como por ejemplo almacenar los nombres de las personas ingresadas en tu programa. En este caso, las listas nos permiten solucionar este tipo de problemas, pues en una misma lista podremos almacenar todos esos valores, sin importar cuántos sean.

Para declarar una lista en Python, se deben seguir las mismas normas básicas que se siguen para declarar una variable cualquiera, con un pequeño cambio en la sintaxis:

Todo muy claro, excepto por los "[]" o el uso de list(). Creamos una lista con un nombre cualquiera (nombre_de_la_lista u otra_lista) y le asignamos inicialmente una lista vacía. Sí, así es los corchetes "[]" sin nada en su interior crear una lista vacía. De hecho, al usar list(), sin poner nada entre los paréntesis, obtenemos lo mismo.

Una vez la lista es creada, podemos agregarle elementos, quitarlos, obtenerlos, y varias cosas más. Sin embargo, también podemos crear listas con elementos en su interior desde el comienzo.
## Tuples (tuplas)
A diferencia de las listas, las tuplas son como cofres encantados. En términos más formales, una tupla es una estructura de datos similar a una lista, pero con una distinción fundamental: ¡son inmutables! ¿Qué significa eso? Pues bien, una vez que colocas algo valioso en tu cofre (tupla), no puedes cambiar ni añadir más tesoros. Es como sellar un pacto mágico que preserva la integridad de los elementos contenidos.

Ahora, ¿por qué esta peculiaridad puede ser emocionante? Imagina que tienes datos críticos que no deberían alterarse accidentalmente. Las tuplas ofrecen una garantía de seguridad al proporcionar una capa adicional de inmutabilidad. Así, cuando necesitas preservar la integridad de ciertos datos, las tuplas entran en acción.

A diferencia de las listas, las tuplas son como cofres encantados. En términos más formales, una tupla es una estructura de datos similar a una lista, pero con una distinción fundamental: ¡son inmutables! ¿Qué significa eso? Pues bien, una vez que colocas algo valioso en tu cofre (tupla), no puedes cambiar ni añadir más tesoros. Es como sellar un pacto mágico que preserva la integridad de los elementos contenidos.

Ahora, ¿por qué esta peculiaridad puede ser emocionante? Imagina que tienes datos críticos que no deberían alterarse accidentalmente. Las tuplas ofrecen una garantía de seguridad al proporcionar una capa adicional de inmutabilidad. Así, cuando necesitas preservar la integridad de ciertos datos, las tuplas entran en acción.
# Referencias
González, J. D. M. (2021, 2 junio). Listas (arreglos o vectores). https://www.programarya.com/Cursos/Python/estructuras-de-datos/listas

Maldonado, R. (2024, 10 abril). Cómo definir un constructor en Python. KeepCoding Bootcamps. https://keepcoding.io/blog/como-definir-un-constructor-en-python/

Qué son las clases en Python, para qué sirven y cómo funcionan. (2023, 26 abril). HubSpot. https://blog.hubspot.es/website/clases-python