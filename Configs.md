# Editar Configs (hpp)

## HPP (C++ Header)

Por motivos desconocidos, Bohemia Interactive ha decidido no usar su propio formato para los archivos de configuracion, sino copiar el formato de C++; el cual claramente no esta pensado para configurar juegos. Esto conlleva una serie de propiedades peculiares de los archivos.

### Numeros

Los numeros no tienen gran dificultad; se escriben tal cual y funcionan sin mas.

Ejemplo: `123`

### Texto

Un *String* es un trozo de texto. Se tiene que escribir entre comillas para que el juego sepa donde empieza y donde termina, y pueda diferenciarlo del resto del config.

Ejemplo: `"La palabra clave class define una nueva clase"`

Un string debera terminar siempre en la misma linea de codigo en la que empieza.
Un string con varias lineas se puede escribir asi: `"Primera Linea\nSegunda Linea"`

### Arrays

Un array es una serie de varios valores. Por ejemplo: `{20.43, 109.98}` es un array que contiene dos numeros: `20.43` y `109.98`. Tienen varias utilidades, como representar coordenadas, listas de items, etc.

### Clases

La clase es una unidad de configuracion que tiene un **nombre unico**, y una serie de **miembros**. Estos miembros pueden ser otras clases, entre otros muchos.

```cpp
class Siris {
  nombre = "Siris Life";
  swag = "Muchisimo";
  admins[] = {"Foo", "Bar"};
};
```

En este ejemplo se puede observar que el formato para definir una clase es la palabra clave `class`, seguida del nombre de la classe y la definicion de la classe entre `{` y `}`. Despues de la definicion de una clase siempre hace falta un `;`.

La clase del ejemplo (`Siris`) tiene los atributos `nombre` y `swag`; ambos contienen *texto* y el atributo `admins`, un array de strings. El `[]` al final del nombre indica que es un array, el contenido del array esta entre `{` y `}` y los elementos estan separados por `,`.