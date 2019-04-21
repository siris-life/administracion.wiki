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

Un array puede contener otros arrays como elementos. Por ejemplo:

```cpp
{
	{ "hgun_Rook40_F", "", 6500, 3250, "" },
	{ "hgun_Pistol_01_F", "", 7000, 3500, "" },
	{ "hgun_Pistol_heavy_02_F", "", 9850, 4925, "" },
	{ "hgun_ACPC2_F", "", 11500, 5750, "" },
	{ "SMG_05_F", "", 18000, 9000, "" },
	{ "hgun_PDW2000_F", "", 20000, 10000, "" }
}
```

Notese que todos los arrays tienen sus elementos separados con comas. Despues del ultimo elemento de un array no hay coma; esto se tiene que tener en cuenta al añadir elementos nuevos al final, borrar el ultimo elemento o al cambiar elementos de orden.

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