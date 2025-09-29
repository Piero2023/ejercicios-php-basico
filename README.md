# 📘 Ejercicios de repaso – PHP básico

Este documento reúne ejercicios resueltos de cada tema visto en el plan de estudio de PHP. Cada ejemplo incluye su código y una explicación breve para entender cómo funciona.

---

## 1️⃣ Arrays y funciones básicas

```php
<?php
$frutas = ["Manzana", "Pera", "Naranja"];
$verduras = ["Zanahoria", "Lechuga"];

echo "Cantidad de frutas: " . count($frutas) . "<br>";

$comida = array_merge($frutas, $verduras);
print_r($comida);
?>
```

👉 Aquí usamos dos funciones muy comunes con arrays:

* `count()` devuelve cuántos elementos hay en un array (`3` en el caso de `$frutas`).
* `array_merge()` combina varios arrays en uno solo.

---

## 2️⃣ Strings

```php
<?php
$texto = "Aprendiendo PHP es divertido";

echo "Longitud: " . strlen($texto) . "<br>";
echo "Subcadena: " . substr($texto, 0, 11);
?>
```

👉 Trabajamos con funciones de texto:

* `strlen()` devuelve la cantidad de caracteres de un string.
* `substr(cadena, inicio, longitud)` extrae una parte del texto (en este caso `"Aprendiendo"`).

---

## 3️⃣ Formularios + `$_POST`

```php
<!-- archivo form.php -->
<form method="post">
    <input type="text" name="nombre" placeholder="Escribe tu nombre">
    <button type="submit">Enviar</button>
</form>

<?php
if ($_SERVER["REQUEST_METHOD"] === "POST") {
    $nombre = $_POST["nombre"];
    echo "Hola, $nombre 👋";
}
?>
```

👉 Este ejemplo conecta un formulario con PHP:

* El formulario envía datos con el método **POST**.
* Con `$_SERVER["REQUEST_METHOD"]` comprobamos si hubo un envío.
* Con `$_POST["nombre"]` obtenemos lo que escribió el usuario.

---

## 4️⃣ Manejo de archivos

```php
<?php
// Escribir en archivo
file_put_contents("notas.txt", "Primera nota en PHP\n", FILE_APPEND);

// Leer archivo
$contenido = file_get_contents("notas.txt");
echo nl2br($contenido);
?>
```

👉 Trabajamos con archivos de texto:

* `file_put_contents()` guarda texto en un archivo. Si no existe, lo crea.
* `FILE_APPEND` hace que no se borre lo anterior, sino que agregue al final.
* `file_get_contents()` lee todo el archivo.
* `nl2br()` convierte los saltos de línea en `<br>` para mostrarlos en el navegador.

---

## 5️⃣ Sesiones

```php
<?php
session_start();

if (!isset($_SESSION["visitas"])) {
    $_SESSION["visitas"] = 1;
} else {
    $_SESSION["visitas"]++;
}

echo "Has visitado esta página " . $_SESSION["visitas"] . " veces.";
?>
```

👉 Ejemplo de sesión:

* `session_start()` inicia o recupera la sesión de un usuario.
* `$_SESSION` es un array especial donde guardamos datos que se mantienen mientras dure la sesión del navegador.
* Aquí se guarda un contador de visitas.

---

## 6️⃣ Programación orientada a objetos (POO)

```php
<?php
class Persona {
    public $nombre;

    public function __construct($nombre) {
        $this->nombre = $nombre;
    }

    public function saludar() {
        return "Hola, soy " . $this->nombre;
    }
}

$usuario = new Persona("Piero");
echo $usuario->saludar();
?>
```

👉 Conceptos claves de POO:

* `class` define una clase.
* `__construct()` es el **constructor**, se ejecuta automáticamente cuando se crea un objeto.
* `$this->` se usa dentro de la clase para acceder a sus propiedades o métodos.
* Aquí se crea una persona y se muestra un saludo.

---

## 7️⃣ Mini CRUD con arrays

```php
<?php
$usuarios = [];

if ($_SERVER["REQUEST_METHOD"] === "POST") {
    $usuarios[] = $_POST["usuario"];
}
?>

<form method="post">
    <input type="text" name="usuario" placeholder="Nuevo usuario" required>
    <button type="submit">Agregar</button>
</form>

<h3>Lista de usuarios:</h3>
<ul>
    <?php foreach ($usuarios as $u): ?>
        <li><?= $u ?></li>
    <?php endforeach; ?>
</ul>
```

👉 Este mini CRUD sin base de datos muestra cómo manejar datos con formularios y arrays:

* El usuario escribe un nombre y lo envía con `POST`.
* El valor se guarda en el array `$usuarios`.
* Con `foreach` se recorren los usuarios y se muestran en una lista.

---
