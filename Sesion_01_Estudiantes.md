| <div align="right"><img src="../Logo-UNA-Rojo_FondoTransparente%20(2).png" width="120" alt="Logo UNA" /></div> | | <p align="right"><img src="../images.jpeg" width="120" alt="Logo EscINF" /></p> |
|:----------------------------------------------------|:-------------------------------------------------------------:|------------------------------------------------------------:|

**Programa de curso** · **Programación II**  
**Carrera:** Ingeniería de Sistemas de Información con grado en Bachillerato y salida lateral de Diplomado en Programación de Aplicaciones Informáticas.

---

# Semana 4 – Sesión 1 (Estudiantes)

**Duración:** 2 horas  
**Tema:** Principio de Sustitución de Liskov (LSP)

---

## Explicación (resumen)

- **LSP:** Los objetos de una clase derivada deben poder sustituir a los de la base sin alterar las propiedades deseables del programa. No debilitar precondiciones ni fortalecer postcondiciones; no cambiar el contrato (por ejemplo no lanzar excepciones nuevas que la base no lanza).

---

## Espacio para tu código

### Ejercicio 1: Violación de LSP

Escriba una jerarquía que **viole** LSP (por ejemplo `Rectangulo`/`Cuadrado` donde `Cuadrado::setAncho` cambie también el alto, rompiendo la expectativa del cliente que usa `Rectangulo&`). Documente en comentarios por qué se viola LSP.






```cpp
// Rectangulo y Cuadrado que violan LSP; comentar la violación

```

### Ejercicio 2: Cumplir LSP

Rediseñe el ejemplo anterior (o use otra jerarquía) para que las derivadas cumplan el mismo contrato que la base. Por ejemplo: interfaz `Figura` con `area()` y clases que la implementen sin restricciones adicionales incompatibles.

```cpp
// Figura, Rectangulo, Cuadrado (o similares) que cumplan LSP

```

---

## Criterios de validación (para el profesor)

- [ ] Explicación clara de la violación y del cumplimiento
- [ ] Constructores con asignación en cuerpo si hay parámetros que asignar
- [ ] Uso de `using namespace std;`




# Ejercicio: Violación del Principio de Sustitución de Liskov (LSP)

## Objetivo

Construir una jerarquía de clases en C++ que **viole el Principio de Sustitución de Liskov (LSP)**.

El principio LSP establece que:

> Si `S` es subtipo de `T`, entonces los objetos de tipo `T` deben poder ser reemplazados por objetos de tipo `S` sin alterar el comportamiento correcto del programa.

En términos simples:
**Una clase derivada no debe cambiar el comportamiento esperado de la clase base.**

---

# Importante

El siguiente ejemplo **NO viola LSP**:

```cpp
class Figura {
public:
    virtual double area() const = 0;
};
```

Con clases derivadas como:

```cpp
class Rectangulo : public Figura { ... }
class Cuadrado : public Figura { ... }
```

Esto **sí cumple LSP**, porque todas las figuras pueden calcular su área correctamente.

Por lo tanto, **este tipo de jerarquía no se acepta para el ejercicio**.

---

# Qué deben hacer

## 1. Crear una clase base

La clase base debe definir un **comportamiento claro** que el cliente espera.

Ejemplo:

* `Rectangulo`
* métodos:

  * `setAncho(double)`
  * `setAlto(double)`
  * `area()`

El contrato esperado sería:

* `setAncho()` modifica **solo el ancho**
* `setAlto()` modifica **solo el alto**

---

## 2. Crear una clase derivada que rompa el contrato

La clase derivada debe **cambiar el comportamiento esperado de la clase base**.

Ejemplo clásico:

```cpp
class Cuadrado : public Rectangulo
```

En esta clase:

* `setAncho()` cambia **ancho y alto**
* `setAlto()` cambia **ancho y alto**

Esto rompe el contrato del rectángulo.

---

## 3. Crear una función cliente

Deben crear una función que use la clase base.

Ejemplo:

```cpp
void usarRectangulo(Rectangulo& r)
```

Dentro de la función:

```cpp
r.setAncho(5);
r.setAlto(4);
cout << r.area();
```

El cliente espera:

```
Área = 20
```

Pero si se usa un `Cuadrado`, el resultado puede ser:

```
Área = 16
```

Esto demuestra que **la sustitución rompe el comportamiento esperado**, por lo tanto **se viola LSP**.

---

# Qué deben explicar en comentarios

Su código debe incluir comentarios que expliquen:

## 1. El contrato de la clase base

Ejemplo:

```cpp
// En Rectangulo se espera que setAncho cambie solo el ancho
// y setAlto cambie solo el alto.
```

---

## 2. Cómo la clase derivada rompe el contrato

Ejemplo:

```cpp
// Cuadrado viola LSP porque redefine setAncho y setAlto
// modificando simultáneamente ancho y alto.
```

---

## 3. Dónde se ve el problema en el cliente

Ejemplo:

```cpp
// La función cliente espera que el área sea 20.
// Con Cuadrado el resultado es diferente.
```

---

# Estructura mínima del programa

El ejercicio debe contener:

* Una **clase base**
* Una **clase derivada**
* **Al menos un método virtual redefinido**
* Una **función cliente** que use la clase base
* Evidencia de que la sustitución rompe el comportamiento esperado
* Comentarios explicando la violación de LSP

---

# Qué NO se acepta

No se aceptan ejemplos donde:

* solo existan clases que implementan correctamente una interfaz
* no exista ruptura del contrato
* no haya función cliente
* no se explique la violación

Ejemplo **incorrecto para este ejercicio**:

```cpp
class Figura {
public:
    virtual double area() const = 0;
};
```

Con clases derivadas que solo implementan `area()`.

---

# Ejemplo de otras ideas válidas

También pueden usar otros escenarios como:

### Ejemplo 1

* `Ave`
* `Pinguino` que no puede volar

### Ejemplo 2

* `CuentaBancaria`
* `CuentaBloqueada` que no permite retirar dinero

Si la subclase rompe las expectativas del cliente, se estaría violando LSP.

---

# Criterios de evaluación

| Criterio                      | Puntos |
| ----------------------------- | ------ |
| Definición correcta de clases | 2      |
| Violación clara de LSP        | 3      |
| Uso de función cliente        | 2      |
| Comentarios explicativos      | 2      |
| Código compilable             | 1      |

**Total: 10 puntos**

---

# Entrega

Debe entregar:

* Archivo `.cpp`
* Código compilable
* Comentarios explicando claramente la violación de LSP

---
