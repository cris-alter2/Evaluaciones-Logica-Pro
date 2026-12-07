# 🎮 Taller de refuerzo: primeros pasos con JavaScript

¡Vamos a practicar JavaScript! En este taller repasarás variables, tipos de datos, operaciones y mensajes.

Trabajaremos en **Programiz**. Puedes avanzar a tu ritmo, repetir los ejercicios y cambiar los ejemplos.

**Este taller es para repasar. No tienes que entregar nada.**

## 🎯 ¿Qué vamos a practicar?

- Mostrar mensajes con `console.log()`.
- Guardar datos con `let` y `const`.
- Elegir nombres para las variables.
- Reconocer `string`, `number` y `boolean`.
- Consultar tipos con `typeof`.
- Convertir texto a número con `Number()`.
- Realizar operaciones matemáticas.
- Construir mensajes con plantillas de texto.
- Relacionar PSeInt con JavaScript.

---

## 🧰 Nuestro espacio de trabajo: Programiz

👉 [Abrir Programiz para JavaScript](https://www.programiz.com/javascript/online-compiler/)

### ¿Cómo ejecutar un ejercicio?

1. Abre Programiz.
2. Busca el editor **main.js**.
3. Borra el código de ejemplo.
4. Escribe o copia el código que quieres practicar.
5. Presiona **Run**.
6. Observa el resultado en **Output**.

Prueba:

```javascript
console.log("¡Hola! Estoy aprendiendo JavaScript.");
```

En **Output** aparecerá:

```text
¡Hola! Estoy aprendiendo JavaScript.
```

> [!TIP]
> Ejecuta un ejercicio a la vez. Para repetirlo, cambia los valores y presiona nuevamente **Run**.

> [!NOTE]
> En los ejercicios principales escribiremos los datos directamente en las variables. Así podrás practicar sin depender de ventanas de entrada con `prompt()`. Al final encontrarás un repaso de esa función.

---

## 1. 👋 Nuestros primeros mensajes

`console.log()` muestra información en **Output**.

Los textos se escriben entre comillas:

```javascript
console.log("Hola mundo");
console.log("Me gusta aprender a programar");
```

También podemos mostrar el resultado de una operación:

```javascript
console.log(2 + 3);
```

Resultado:

```text
5
```

### ✏️ Practica

Escribe tres instrucciones que muestren:

- Tu nombre.
- Tu comida favorita.
- Algo que te gustaría aprender.

<details>
<summary>💡 Ver una posible solución</summary>

```javascript
console.log("Me llamo Ana");
console.log("Mi comida favorita es la pizza");
console.log("Quiero aprender a crear videojuegos");
```

Cambia los mensajes por tus propias respuestas.

</details>

### 🤔 ¿Qué diferencia hay?

Antes de ejecutar, piensa qué mostrará cada línea:

```javascript
console.log(2 + 3);
console.log("2 + 3");
```

<details>
<summary>Ver respuesta</summary>

```text
5
2 + 3
```

En la primera línea, JavaScript realiza la suma.

En la segunda, muestra el texto que está entre comillas.

</details>

---

## 2. 📦 Las variables guardan información

Una variable permite guardar un valor y usarlo después.

```javascript
const nombre = "Ana";
const comida = "pizza";

console.log(nombre);
console.log(comida);
```

En este ejemplo:

- `const` declara una variable.
- `nombre` y `comida` son sus nombres.
- `=` asigna un valor.
- `"Ana"` y `"pizza"` son los valores guardados.

### ✏️ Practica

Crea estas variables:

- `nombre`: tu nombre.
- `edad`: tu edad.
- `ciudad`: la ciudad donde vives.

Después, muestra cada una con `console.log()`.

<details>
<summary>💡 Ver una posible solución</summary>

```javascript
const nombre = "Leo";
const edad = 12;
const ciudad = "Bogotá";

console.log(nombre);
console.log(edad);
console.log(ciudad);
```

Observa que el nombre y la ciudad llevan comillas. La edad está escrita como un número.

</details>

---

## 3. ⭐ let y const en un videojuego

Usamos `let` cuando necesitamos reasignar un valor:

```javascript
let puntos = 0;
puntos = 10;

console.log(puntos); // 10
```

Usamos `const` cuando no vamos a reasignarlo:

```javascript
const nombreJugador = "Luna";

console.log(nombreJugador);
```

### ✏️ Practica

1. Guarda el nombre de un jugador usando `const`.
2. Crea una variable `puntos` usando `let`.
3. Asígnale inicialmente el valor `0`.
4. Cambia los puntos a `15`.
5. Muestra el nombre y los puntos.

<details>
<summary>💡 Ver una posible solución</summary>

```javascript
const nombreJugador = "Luna";
let puntos = 0;

puntos = 15;

console.log(nombreJugador);
console.log(puntos);
```

Cuando actualizamos `puntos`, no repetimos `let`, porque la variable ya existe.

</details>

### 🎮 Un personaje pierde una vida

Predice el resultado:

```javascript
let vidas = 3;
vidas = vidas - 1;

console.log(vidas);
```

<details>
<summary>Ver respuesta</summary>

El resultado es `2`.

JavaScript toma el valor actual de `vidas`, le resta uno y guarda el nuevo resultado en la misma variable.

</details>

> [!IMPORTANT]
> Una variable declarada con `const` debe recibir un valor al crearla y no puede reasignarse después.

---

## 4. 🏷️ Nombres claros para las variables

El nombre de una variable debe ayudarnos a entender qué guarda.

```javascript
const nombreMascota = "Luna";
const precioCuaderno = 5000;
let cantidadVidas = 3;
```

Recuerda:

- No uses espacios.
- No comiences con un número.
- No uses palabras reservadas como `let` o `const`.
- JavaScript distingue mayúsculas y minúsculas: `edad` y `Edad` son nombres diferentes.

La forma `nombreMascota` se llama **camelCase**. La primera palabra comienza en minúscula y las siguientes comienzan con mayúscula.

### ✏️ Practica

¿Cuáles nombres son válidos?

```text
nombreUsuario
2edad
precio producto
cantidadTotal
nombre_usuario
```

<details>
<summary>💡 Ver respuestas</summary>

| Nombre | ¿Es válido? | Explicación |
|---|---|---|
| `nombreUsuario` | Sí | Usa camelCase. |
| `2edad` | No | Comienza con un número. |
| `precio producto` | No | Contiene un espacio. |
| `cantidadTotal` | Sí | Usa camelCase. |
| `nombre_usuario` | Sí | El guion bajo está permitido. |

Podemos corregir los nombres inválidos así:

```javascript
const edad2 = 12;
const precioProducto = 5000;
```

</details>

---

## 5. 🔎 Detectives de tipos de datos

No todos los datos representan lo mismo.

| Tipo | ¿Qué representa? | Ejemplos |
|---|---|---|
| `string` | Texto | `"Ana"`, `"Hola"`, `"123"` |
| `number` | Números | `12`, `5000`, `3.5` |
| `boolean` | Valores de verdad | `true`, `false` |

Observa:

```javascript
const nombre = "Ana";
const edad = 12;
const esEstudiante = true;
```

Las comillas cambian el tipo:

```javascript
123   // number
"123" // string
```

### ✏️ Practica

Identifica el tipo de cada valor:

```javascript
"Hola"
25
false
"false"
12.5
"123"
```

<details>
<summary>💡 Ver respuestas</summary>

| Valor | Tipo |
|---|---|
| `"Hola"` | `string` |
| `25` | `number` |
| `false` | `boolean` |
| `"false"` | `string` |
| `12.5` | `number` |
| `"123"` | `string` |

`false` es un booleano. `"false"` es un texto porque está entre comillas.

</details>

---

## 6. 🕵️ typeof nos ayuda a investigar

El operador `typeof` permite consultar el tipo de un valor.

```javascript
console.log(typeof "Hola");
console.log(typeof 25);
console.log(typeof true);
```

Resultado:

```text
string
number
boolean
```

### ✏️ Practica

Copia este código y agrega las instrucciones necesarias para consultar el tipo de cada variable:

```javascript
const nombrePersonaje = "Rayo";
let energia = 100;
const tieneEscudo = true;
```

<details>
<summary>💡 Ver una posible solución</summary>

```javascript
const nombrePersonaje = "Rayo";
let energia = 100;
const tieneEscudo = true;

console.log(typeof nombrePersonaje);
console.log(typeof energia);
console.log(typeof tieneEscudo);
```

Resultado:

```text
string
number
boolean
```

</details>

### 🔄 Experimenta

Cambia:

```javascript
let energia = 100;
```

por:

```javascript
let energia = "100";
```

Ejecuta nuevamente y observa cómo cambia su tipo.

---

## 7. ➕ Operaciones matemáticas

JavaScript permite realizar operaciones con números.

| Operador | Operación |
|---|---|
| `+` | Suma |
| `-` | Resta |
| `*` | Multiplicación |
| `/` | División |

Ejemplo:

```javascript
const numero1 = 8;
const numero2 = 2;

console.log(numero1 + numero2);
console.log(numero1 - numero2);
console.log(numero1 * numero2);
console.log(numero1 / numero2);
```

Resultado:

```text
10
6
16
4
```

### ✏️ Practica

Cambia los valores a `12` y `3`.

Antes de presionar **Run**, calcula los cuatro resultados.

<details>
<summary>💡 Ver respuestas</summary>

```text
15
9
36
4
```

</details>

---

## 8. 🔄 Convertir texto a número

Un texto puede contener dígitos y seguir siendo texto:

```javascript
const edadTexto = "12";

console.log(typeof edadTexto); // "string"
```

Podemos convertirlo con `Number()`:

```javascript
const edadTexto = "12";
const edadNumero = Number(edadTexto);

console.log(edadNumero);        // 12
console.log(typeof edadNumero); // "number"
```

### ✏️ Practica

Tienes estos valores:

```javascript
const numero1Texto = "8";
const numero2Texto = "2";
```

Conviértelos a números y muestra su suma.

<details>
<summary>💡 Ver una posible solución</summary>

```javascript
const numero1Texto = "8";
const numero2Texto = "2";

const numero1 = Number(numero1Texto);
const numero2 = Number(numero2Texto);

console.log(numero1 + numero2); // 10
```

Las variables originales siguen guardando texto. Los valores convertidos se guardan en las nuevas variables.

</details>

---

## 9. 🧩 ¿Sumar o unir?

El operador `+` puede sumar números o unir textos.

```javascript
console.log(5 + 2);   // 7
console.log("5" + 2); // "52"
```

En el segundo ejemplo, JavaScript convierte el `2` en texto y lo une con `"5"`.

Unir textos se llama **concatenar**.

### Conversión implícita

JavaScript realiza la conversión automáticamente:

```javascript
"5" + 2 // "52"
```

### Conversión explícita

Nosotros indicamos la conversión con `Number()`:

```javascript
Number("5") + 2 // 7
```

### ✏️ Practica

Predice el resultado y su tipo:

```javascript
"10" + 5
Number("10") + 5
"10" - 5
"3" + "4"
Number("3") + Number("4")
```

Para ver los resultados en Programiz, coloca cada expresión dentro de `console.log()`.

<details>
<summary>💡 Ver respuestas y código</summary>

```javascript
console.log("10" + 5);         // "105"
console.log(Number("10") + 5); // 15
console.log("10" - 5);         // 5
console.log("3" + "4");        // "34"
console.log(Number("3") + Number("4")); // 7
```

| Expresión | Resultado | Tipo |
|---|---|---|
| `"10" + 5` | `"105"` | `string` |
| `Number("10") + 5` | `15` | `number` |
| `"10" - 5` | `5` | `number` |
| `"3" + "4"` | `"34"` | `string` |
| `Number("3") + Number("4")` | `7` | `number` |

El operador `-` no concatena textos. En `"10" - 5`, JavaScript convierte `"10"` en número para hacer la resta.

</details>

> [!NOTE]
> En Output, un texto como `"105"` puede aparecer sin comillas. Si tienes dudas sobre su tipo, compruébalo con `typeof`.

---

## 10. 📝 Mensajes con plantillas de texto

Las plantillas permiten insertar valores dentro de un mensaje.

Usan comillas invertidas y `${...}`:

```javascript
const nombre = "Ana";
const edad = 12;

console.log(`Hola ${nombre}, tienes ${edad} años.`);
```

Resultado:

```text
Hola Ana, tienes 12 años.
```

JavaScript reemplaza `${nombre}` y `${edad}` por sus valores.

### ✏️ Practica

Crea variables para guardar tu nombre y tu materia favorita. Después, muestra un mensaje con ambas.

<details>
<summary>💡 Ver una posible solución</summary>

```javascript
const nombre = "Leo";
const materia = "Ciencias";

console.log(`A ${nombre} le gusta estudiar ${materia}.`);
```

</details>

### 🔄 Cambia la forma del mensaje

Transforma esta concatenación en una plantilla:

```javascript
const producto = "cuaderno";
const precio = 5000;

console.log("El producto " + producto + " cuesta " + precio);
```

<details>
<summary>💡 Ver respuesta</summary>

```javascript
const producto = "cuaderno";
const precio = 5000;

console.log(`El producto ${producto} cuesta ${precio}`);
```

</details>

---

## 11. 💬 Una suma con mensaje

Vamos a combinar conversiones, operaciones y plantillas.

### ✏️ Practica

1. Guarda `"10"` y `"5"` como textos.
2. Conviértelos a números.
3. Guarda la suma en una variable.
4. Muestra el mensaje `La suma es 15`.

<details>
<summary>💡 Ver una posible solución paso a paso</summary>

```javascript
// Guardamos los textos.
const texto1 = "10";
const texto2 = "5";

// Convertimos los textos a números.
const numero1 = Number(texto1);
const numero2 = Number(texto2);

// Sumamos.
const suma = numero1 + numero2;

// Mostramos un mensaje.
console.log(`La suma es ${suma}`);
```

Resultado:

```text
La suma es 15
```

También podemos calcular directamente dentro de la plantilla:

```javascript
console.log(`La suma es ${numero1 + numero2}`);
```

Ambas formas producen el mismo resultado.

</details>

---

## 12. 🛒 Practiquemos todo: una compra

Imagina que compras varios cuadernos y quieres conocer el total.

### ✏️ Practica

Crea un programa que:

1. Guarde el nombre de un producto.
2. Guarde su precio como texto, por ejemplo `"5000"`.
3. Guarde la cantidad como texto, por ejemplo `"3"`.
4. Convierta el precio y la cantidad a números.
5. Multiplique el precio por la cantidad.
6. Muestre un resumen con plantillas de texto.

El resultado esperado es:

```text
Producto: cuaderno
Precio por unidad: 5000
Cantidad: 3
Total a pagar: 15000
```

<details>
<summary>💡 Ver una posible solución</summary>

```javascript
const producto = "cuaderno";

const precioTexto = "5000";
const cantidadTexto = "3";

const precio = Number(precioTexto);
const cantidad = Number(cantidadTexto);

const total = precio * cantidad;

console.log(`Producto: ${producto}`);
console.log(`Precio por unidad: ${precio}`);
console.log(`Cantidad: ${cantidad}`);
console.log(`Total a pagar: ${total}`);
```

</details>

### 🧪 Cambia los datos y vuelve a ejecutar

| Producto | Precio | Cantidad | Total esperado |
|---|---:|---:|---:|
| Cuaderno | 5000 | 3 | 15000 |
| Lápiz | 1500 | 4 | 6000 |
| Borrador | 800 | 2 | 1600 |

### 🤔 Piensa

- ¿Qué variables contienen texto?
- ¿Qué variables contienen números?
- ¿Qué muestra `typeof total`?
- ¿Qué debes cambiar para calcular una compra diferente?

> [!TIP]
> Escribe los valores sin símbolos de moneda ni separadores de miles: `"5000"`, no `"$5.000"`. Para decimales, utiliza un punto: `"12.5"`.

---

## 13. 🔁 Cambiar una variable y recalcular

Observa este programa:

```javascript
const precio = 1000;
let cantidad = 2;
let total = precio * cantidad;

console.log(total); // 2000

cantidad = 4;

console.log(total); // Sigue siendo 2000
```

¿Por qué el total sigue siendo `2000`?

Porque `total` guarda el resultado de la operación que ya se ejecutó. Cambiar `cantidad` no repite automáticamente esa operación.

### ✏️ Practica

Agrega una instrucción para recalcular el total después de cambiar la cantidad.

<details>
<summary>💡 Ver una posible solución</summary>

```javascript
const precio = 1000;
let cantidad = 2;
let total = precio * cantidad;

console.log(`Total inicial: ${total}`);

cantidad = 4;
total = precio * cantidad;

console.log(`Nuevo total: ${total}`);
```

Resultado:

```text
Total inicial: 2000
Nuevo total: 4000
```

</details>

---

## 14. 📥 Repaso de entrada: PSeInt y prompt()

En los ejercicios anteriores escribimos los datos directamente en las variables. También podemos crear programas que reciban información del usuario.

### En PSeInt

```text
Algoritmo Saludo
    Definir nombre Como Caracter;

    Escribir "¿Cómo te llamas?";
    Leer nombre;

    Escribir "Hola ", nombre;
FinAlgoritmo
```

- `Escribir` presenta la pregunta.
- `Leer` recibe el nombre.
- El último `Escribir` muestra el saludo.

### En JavaScript con prompt()

```javascript
const nombre = prompt("¿Cómo te llamas?");
console.log(`Hola ${nombre}`);
```

`prompt()` presenta la pregunta y recibe una respuesta.

> [!IMPORTANT]
> Si Programiz muestra `prompt is not defined`, esa función no está disponible en ese entorno de ejecución. Para continuar allí, escribe el dato directamente en la variable:
>
> ```javascript
> const nombre = "Ana";
> console.log(`Hola ${nombre}`);
> ```

### ¿Qué devuelve prompt()?

Cuando aceptamos una respuesta, devuelve texto, incluso si escribimos dígitos.

Por eso, para calcular con una entrada numérica podemos usar:

```javascript
const edad = Number(prompt("¿Cuántos años tienes?"));
console.log(`El próximo año tendrás ${edad + 1} años.`);
```

Para repasar la misma conversión en Programiz sin `prompt()`:

```javascript
const respuesta = "12";
const edad = Number(respuesta);

console.log(`El próximo año tendrás ${edad + 1} años.`);
```

Si el usuario cancela una ventana de `prompt()`, la función devuelve `null`.

---

## 15. 🚦 ¿Qué pasa si el texto no contiene un número?

No todos los textos se pueden convertir en un número válido.

```javascript
console.log(Number("25"));   // 25
console.log(Number("3.5"));  // 3.5
console.log(Number("gato")); // NaN
```

`NaN` indica que la conversión no produjo un número válido.

Podemos detectarlo con `Number.isNaN()`:

```javascript
const resultado = Number("gato");

console.log(Number.isNaN(resultado)); // true
```

### ✏️ Explora

Antes de ejecutar, predice los resultados:

```javascript
console.log(Number("100"));
console.log(Number("hola"));
console.log(Number(""));
console.log(Number(null));
```

<details>
<summary>💡 Ver respuestas</summary>

```text
100
NaN
0
0
```

Una cadena vacía y `null` se convierten en cero con `Number()`.

Por eso, cuando un programa recibe respuestas del usuario, debe revisar si están vacías o si el usuario canceló antes de convertirlas.

</details>

---

## 🧠 Preguntas para repasar

Intenta responder con tus propias palabras:

1. ¿Para qué sirve una variable?
2. ¿Cuándo utilizarías `let`?
3. ¿Cuándo utilizarías `const`?
4. ¿Qué diferencia hay entre `20` y `"20"`?
5. ¿Para qué sirve `typeof`?
6. ¿Qué hace `Number()`?
7. ¿Por qué `"5" + 2` produce `"52"`?
8. ¿Qué colocamos dentro de `${...}`?
9. ¿Qué instrucciones usamos para recibir datos y mostrar mensajes en PSeInt?
10. ¿Dónde aparecen los resultados de `console.log()` en Programiz?

<details>
<summary>💡 Ver respuestas orientativas</summary>

1. Una variable permite guardar un valor y usarlo después.
2. Usamos `let` cuando necesitamos reasignar su valor.
3. Usamos `const` cuando no vamos a reasignar su valor.
4. `20` es un número y `"20"` es un texto.
5. `typeof` permite consultar el tipo de un valor.
6. `Number()` convierte un valor a tipo numérico. Algunas conversiones producen `NaN`.
7. Porque `+` concatena en ese caso: convierte el `2` en texto y une ambos.
8. Una variable o expresión cuyo valor queremos insertar en el mensaje.
9. `Leer` recibe datos y `Escribir` presenta mensajes.
10. En el panel **Output**.

</details>

---

## ✅ Comprueba lo que aprendiste

- [ ] Puedo ejecutar código con **Run** y revisar **Output**.
- [ ] Muestro mensajes con `console.log()`.
- [ ] Guardo información en variables.
- [ ] Distingo cuándo utilizar `let` y `const`.
- [ ] Elijo nombres de variables válidos.
- [ ] Reconozco `string`, `number` y `boolean`.
- [ ] Consulto tipos con `typeof`.
- [ ] Convierto texto a número con `Number()`.
- [ ] Distingo una suma de una concatenación.
- [ ] Construyo mensajes con plantillas de texto.
- [ ] Entiendo para qué sirven `Leer`, `Escribir` y `prompt()`.

**¡Puedes repetir los ejercicios cuantas veces quieras! Cambia los valores, observa los resultados y trata de explicar qué hace tu código.**
