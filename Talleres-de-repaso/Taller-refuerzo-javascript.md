# 🎮 Taller de refuerzo: primeros pasos con JavaScript

¡Vamos a practicar! En este taller repasarás cómo pedir información, guardarla en variables y mostrar resultados con JavaScript.

Puedes avanzar a tu ritmo, repetir los ejercicios y cambiar los ejemplos. **Este taller es para aprender y practicar: no tienes que entregar nada.**

## 🎯 ¿Qué vamos a repasar?

- Entrada de datos con `prompt()`.
- Salida de información con `console.log()`.
- Variables con `let` y `const`.
- Tipos de datos: `string`, `number` y `boolean`.
- Consulta de tipos con `typeof`.
- Conversión de texto a número con `Number()`.
- Operaciones matemáticas.
- Mensajes con plantillas de texto.
- Diferencias entre PSeInt y JavaScript.

## 🧰 Antes de comenzar

Ejecuta los ejemplos en la consola del navegador o en un entorno de JavaScript que permita usar `prompt()`.

Para abrir la consola del navegador:

1. Abre las herramientas de desarrollo con `F12`.
2. Selecciona **Console** o **Consola**.
3. Escribe un ejemplo y ejecútalo.

> [!NOTE]
> GitHub muestra el código de este taller, pero no ejecuta los ejemplos de JavaScript dentro del README.

> [!TIP]
> Antes de ejecutar un ejemplo, intenta adivinar qué mostrará. Después, compara tu respuesta con el resultado.

---

## 1. 👋 Un saludo con PSeInt y JavaScript

En PSeInt usamos:

- `Escribir` para presentar mensajes.
- `Leer` para recibir datos.

```text
Algoritmo Saludo
    Definir nombre Como Caracter;

    Escribir "¿Cómo te llamas?";
    Leer nombre;

    Escribir "Hola ", nombre;
FinAlgoritmo
```

En JavaScript podemos hacer lo mismo:

```javascript
const nombre = prompt("¿Cómo te llamas?");
console.log(`Hola ${nombre}`);
```

`prompt()` presenta la pregunta y recibe la respuesta. `console.log()` muestra el saludo en la consola.

### ✏️ Practica

Pregunta cuál es la comida favorita del usuario y muestra una respuesta como esta:

```text
Tu comida favorita es la pizza.
```

<details>
<summary>💡 Ver una posible solución</summary>

```javascript
const comida = prompt("¿Cuál es tu comida favorita?");
console.log(`Tu comida favorita es ${comida}.`);
```

Prueba con diferentes comidas.

</details>

---

## 2. 💬 Una presentación personal

Podemos guardar varias respuestas y utilizarlas en un mensaje.

### ✏️ Practica

Pregunta:

1. El nombre.
2. La edad.
3. La ciudad donde vive la persona.

Después, muestra un mensaje como este:

```text
Hola Ana, tienes 12 años y vives en Bogotá.
```

<details>
<summary>💡 Ver una posible solución</summary>

```javascript
const nombre = prompt("¿Cómo te llamas?");
const edad = prompt("¿Cuántos años tienes?");
const ciudad = prompt("¿En qué ciudad vives?");

console.log(`Hola ${nombre}, tienes ${edad} años y vives en ${ciudad}.`);
```

En este ejercicio podemos conservar la edad como texto porque solo vamos a mostrarla, sin hacer cálculos.

</details>

> [!NOTE]
> Cuando aceptas una respuesta, `prompt()` devuelve texto. Si cancelas la ventana, devuelve `null`.

---

## 3. ⭐ Puntos de un videojuego: let y const

Una variable guarda un valor que podemos utilizar después.

Usamos `let` cuando necesitamos cambiar ese valor:

```javascript
let puntos = 0;
puntos = 10;

console.log(puntos); // 10
```

Usamos `const` cuando no vamos a reasignarlo:

```javascript
const nombreJugador = "Ana";
console.log(nombreJugador);
```

### ✏️ Practica

1. Guarda el nombre de tu jugador con `const`.
2. Crea una variable `puntos` con `let` y el valor `0`.
3. Cambia los puntos a `15`.
4. Muestra el nombre y los puntos.

<details>
<summary>💡 Ver una posible solución</summary>

```javascript
const nombreJugador = "Leo";
let puntos = 0;

puntos = 15;

console.log(`El jugador ${nombreJugador} tiene ${puntos} puntos.`);
```

Cuando actualizamos `puntos`, no repetimos `let`: la variable ya existe.

</details>

### 🤔 Piensa

¿Qué usarías para guardar las vidas restantes de un personaje: `let` o `const`?

<details>
<summary>Ver respuesta</summary>

Usaríamos `let` si las vidas van a cambiar durante el juego.

```javascript
let vidas = 3;
vidas = vidas - 1;

console.log(vidas); // 2
```

</details>

---

## 4. 🏷️ Nombres para tus variables

Un buen nombre explica qué información guarda la variable.

```javascript
const nombreMascota = "Luna";
const precioCuaderno = 5000;
let cantidadVidas = 3;
```

Recuerda:

- No uses espacios.
- No comiences con un número.
- No uses palabras reservadas, como `let` o `const`.
- JavaScript distingue mayúsculas y minúsculas: `edad` y `Edad` son nombres diferentes.

La forma `nombreMascota` se llama **camelCase**: la primera palabra empieza en minúscula y las siguientes comienzan con mayúscula.

### ✏️ Practica

¿Cuáles de estos nombres son válidos?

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
| `nombreUsuario` | Sí | Utiliza camelCase. |
| `2edad` | No | Comienza con un número. |
| `precio producto` | No | Contiene un espacio. |
| `cantidadTotal` | Sí | Utiliza camelCase. |
| `nombre_usuario` | Sí | El guion bajo está permitido. |

Podemos corregir los nombres inválidos así:

```javascript
const edad2 = 12;
const precioProducto = 5000;
```

</details>

---

## 5. 🔎 Detectives de tipos de datos

Vamos a trabajar con tres tipos básicos:

| Tipo | ¿Qué guarda? | Ejemplos |
|---|---|---|
| `string` | Texto | `"Hola"`, `"Ana"`, `"123"` |
| `number` | Números | `12`, `5000`, `3.5` |
| `boolean` | Valores de verdad | `true`, `false` |

Las comillas importan:

```javascript
123   // Es un número.
"123" // Es un texto.
```

Podemos consultar el tipo con `typeof`:

```javascript
console.log(typeof "Hola"); // "string"
console.log(typeof 25);     // "number"
console.log(typeof true);   // "boolean"
```

### ✏️ Practica

Adivina el tipo de cada valor. Después, compruébalo con `typeof`.

```javascript
"123"
123
false
"false"
12.5
"JavaScript"
```

<details>
<summary>💡 Ver respuestas</summary>

```javascript
console.log(typeof "123");       // "string"
console.log(typeof 123);         // "number"
console.log(typeof false);       // "boolean"
console.log(typeof "false");     // "string"
console.log(typeof 12.5);        // "number"
console.log(typeof "JavaScript"); // "string"
```

`false` es un booleano, pero `"false"` es un texto porque está entre comillas.

</details>

### 🎮 Prueba con un personaje

```javascript
const nombrePersonaje = "Luna";
let energia = 100;
const tieneEscudo = true;

console.log(typeof nombrePersonaje);
console.log(typeof energia);
console.log(typeof tieneEscudo);
```

Cambia los valores y vuelve a ejecutar el ejemplo.

---

## 6. ➕ Una pequeña calculadora

`prompt()` devuelve texto cuando aceptamos una respuesta, aunque escribamos números.

Para convertir un texto numérico usamos `Number()`:

```javascript
const entrada = prompt("Escribe un número");
const numero = Number(entrada);

console.log(numero + 1);
```

También podemos escribirlo en una sola línea:

```javascript
const numero = Number(prompt("Escribe un número"));
```

### ✏️ Practica

Pide dos números y muestra:

- La suma.
- La resta.
- La multiplicación.

Prueba con `8` y `2`. Deberías obtener `10`, `6` y `16`.

<details>
<summary>💡 Ver una posible solución</summary>

```javascript
const numero1 = Number(prompt("Escribe el primer número"));
const numero2 = Number(prompt("Escribe el segundo número"));

console.log(`Suma: ${numero1 + numero2}`);
console.log(`Resta: ${numero1 - numero2}`);
console.log(`Multiplicación: ${numero1 * numero2}`);
```

Ahora prueba con otros valores y comprueba las operaciones.

</details>

> [!TIP]
> Escribe los números sin símbolos de moneda ni separadores de miles: `5000`, no `$5.000`. Para los decimales, utiliza un punto: `12.5`.

---

## 7. 🧩 ¿Sumar o unir?

El operador `+` puede sumar números o unir textos.

```javascript
"5" + 2 // "52"
```

Como uno de estos valores es texto, JavaScript convierte el `2` en texto y los une. Esto se llama **concatenación**.

La conversión ocurre automáticamente, por eso es **implícita**.

Si convertimos el texto con `Number()`, obtenemos una suma:

```javascript
Number("5") + 2 // 7
```

Esta conversión es **explícita**, porque nosotros la indicamos.

### ✏️ Practica

Predice el resultado y su tipo:

```javascript
"10" + 5
Number("10") + 5
"10" - 5
"3" + "4"
Number("3") + Number("4")
```

<details>
<summary>💡 Ver respuestas</summary>

| Expresión | Resultado | Tipo del resultado |
|---|---|---|
| `"10" + 5` | `"105"` | `string` |
| `Number("10") + 5` | `15` | `number` |
| `"10" - 5` | `5` | `number` |
| `"3" + "4"` | `"34"` | `string` |
| `Number("3") + Number("4")` | `7` | `number` |

El operador `-` no une textos. En `"10" - 5`, JavaScript convierte el texto `"10"` en número para realizar la resta.

</details>

---

## 8. 📝 Mensajes con plantillas de texto

Las plantillas permiten insertar valores dentro de un mensaje.

Utilizan comillas invertidas y `${...}`:

```javascript
const nombre = "Ana";
const edad = 12;

console.log(`Hola ${nombre}, tienes ${edad} años.`);
```

JavaScript reemplaza `${nombre}` y `${edad}` por sus valores.

### ✏️ Practica

Pregunta el nombre de una persona y su materia favorita. Muestra ambas respuestas en un solo mensaje.

<details>
<summary>💡 Ver una posible solución</summary>

```javascript
const nombre = prompt("¿Cómo te llamas?");
const materia = prompt("¿Cuál es tu materia favorita?");

console.log(`A ${nombre} le gusta estudiar ${materia}.`);
```

</details>

### 🔄 Otra forma de escribir el mismo mensaje

Transforma esta concatenación en una plantilla:

```javascript
const producto = "cuaderno";
const precio = 5000;

console.log("El producto " + producto + " cuesta " + precio);
```

<details>
<summary>💡 Ver respuesta</summary>

```javascript
console.log(`El producto ${producto} cuesta ${precio}`);
```

</details>

---

## 9. 🛒 Practiquemos todo: una compra

Vamos a combinar lo aprendido con un pequeño cálculo.

### ✏️ Practica

Crea un programa que:

1. Pregunte el nombre de un producto.
2. Pregunte el precio de una unidad.
3. Pregunte cuántas unidades se van a comprar.
4. Convierta el precio y la cantidad a números.
5. Multiplique el precio por la cantidad.
6. Muestre un resumen de la compra.

Por ejemplo:

```text
Producto: cuaderno
Precio por unidad: 5000
Cantidad: 3
Total a pagar: 15000
```

<details>
<summary>💡 Ver una posible solución explicada</summary>

```javascript
// Recibimos el nombre del producto como texto.
const producto = prompt("¿Qué producto vas a comprar?");

// Convertimos las respuestas numéricas.
const precio = Number(prompt("¿Cuánto cuesta una unidad?"));
const cantidad = Number(prompt("¿Cuántas unidades vas a comprar?"));

// Calculamos el total.
const total = precio * cantidad;

// Mostramos el resumen.
console.log(`Producto: ${producto}`);
console.log(`Precio por unidad: ${precio}`);
console.log(`Cantidad: ${cantidad}`);
console.log(`Total a pagar: ${total}`);
```

Si `precio` vale `5000` y `cantidad` vale `3`, la operación es:

```javascript
5000 * 3 // 15000
```

Utilizamos `const` porque este programa no necesita reasignar los valores después de guardarlos.

</details>

### 🧪 Prueba estos casos

| Producto | Precio | Cantidad | Total esperado |
|---|---:|---:|---:|
| Cuaderno | 5000 | 3 | 15000 |
| Lápiz | 1500 | 4 | 6000 |
| Borrador | 800 | 2 | 1600 |

> [!NOTE]
> Esta versión supone que aceptas las preguntas e introduces números válidos.

### 🤔 Piensa y experimenta

- ¿Qué variable contiene texto?
- ¿Qué variables contienen números?
- ¿Qué muestra `typeof total`?
- ¿Qué ocurre si compras el doble de unidades?

---

## 10. 🚦 ¿Qué pasa si escribo algo inesperado?

Observa:

```javascript
Number("hola"); // NaN
```

`NaN` indica que la conversión no produjo un número válido.

Podemos detectarlo con `Number.isNaN()`:

```javascript
const numero = Number("hola");

console.log(Number.isNaN(numero)); // true
```

También existen estos casos:

```javascript
Number("");   // 0
Number(null); // 0
```

Por eso, un programa más completo debe revisar si la respuesta está vacía o si el usuario canceló antes de convertirla.

### ✏️ Explora

Ejecuta estas instrucciones y observa los resultados:

```javascript
console.log(Number("25"));
console.log(Number("3.5"));
console.log(Number("gato"));
console.log(Number(""));
```

<details>
<summary>💡 Ver respuestas</summary>

```text
25
3.5
NaN
0
```

Un resultado inesperado es una oportunidad para investigar qué recibió el programa y cómo lo procesó.

</details>

---

## ✅ Comprueba lo que aprendiste

Marca lo que ya puedes explicar:

- [ ] Sé para qué sirven `Leer` y `Escribir` en PSeInt.
- [ ] Puedo recibir información con `prompt()`.
- [ ] Puedo mostrar resultados con `console.log()`.
- [ ] Distingo cuándo usar `let` y `const`.
- [ ] Escribo nombres de variables válidos.
- [ ] Reconozco textos, números y booleanos.
- [ ] Consulto tipos con `typeof`.
- [ ] Convierto texto a número con `Number()`.
- [ ] Entiendo la diferencia entre sumar y concatenar.
- [ ] Construyo mensajes con plantillas de texto.

**Puedes volver a cualquier ejercicio, cambiar los datos y probar nuevas ideas. ¡La práctica te ayudará a comprender cada vez mejor tu código!**
