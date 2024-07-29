# Guía de Estilo Java - Basada en Google Java Style Guide
## Introducción

Esta guía de estilo se basa en la [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html "Google Java Style Guide"). A continuación, se resumen las convenciones más importantes que deben seguirse para mantener un código Java limpio y consistente.

## Convenciones de Nomenclatura
#### Clases

 * Utilizar mayúsculas y minúsculas con la primera letra de cada palabra en mayúsculas.
 * Ejemplo: '**Customer**', '**AccountManager**'.

####  Métodos

   * Utilizar verbos en minúsculas y mayúsculas, con la primera letra de cada palabra, excepto la primera, en mayúsculas.
   * Ejemplo: '**calculateTotal**', '**sendEmail**'.

#### Variables
* Utilizar minúsculas y mayúsculas con la primera letra de cada palabra, excepto la primera, en mayúsculas.
* Ejemplo: '**totalAmount**',  '**customerName**'.

#### Constantes

* Utilizar mayúsculas con palabras separadas por guiones bajos.
* Ejemplo: '**MAX_COUNT**', '**DEFAULT_TIMEOUT**'.

## Formato del Código
### Sangría
* Utilizar dos espacios por nivel de sangría. No utilizar tabulaciones.

### Líneas

* Limitar las líneas a un máximo de 100 caracteres.

### Llaves

* Las llaves de apertura **{** deben ir al final de la línea que inicia el bloque.
* Las llaves de cierre **}** deben ir en una nueva línea.

```java
if (condition) {
  // código
} else {
  // código
}
```

### Espaciado

* Añadir un espacio después de **if**, **for**, **catch**, etc.
* No añadir un espacio antes de **(** en las llamadas a métodos y declaraciones de métodos.

```java
if (condition) {
  methodCall();
}
```

## Comentarios
### Comentarios Javadoc

* Utilizar comentarios Javadoc (/** ... */) para describir la funcionalidad de las clases, métodos y campos.

```java
/**
 * Esta clase representa a un cliente en el sistema.
 */
public class Customer {
  private String name;
  private int age;

  /**
   * Constructor de la clase Customer.
   * @param name El nombre del cliente.
   * @param age La edad del cliente.
   */
  public Customer(String name, int age) {
    this.name = name;
    this.age = age;
  }

  /**
   * Obtiene el nombre del cliente.
   * @return El nombre del cliente.
   */
  public String getName() {
    return name;
  }

  /**
   * Establece el nombre del cliente.
   * @param name El nombre del cliente.
   */
  public void setName(String name) {
    this.name = name;
  }
}
```

### Comentarios en Línea

* Utilizar comentarios en línea (**//**) para explicar fragmentos específicos de código.

```java
int count = 5; // Número de elementos en la lista
```

## Otras Convenciones
### Orden de los Modificadores

* El orden de los modificadores debe ser: **public**, **protected**, **private**, **abstract**, **static**, **final**, **transient**, **volatile**, **synchronized**.

```java
public static final int MAX_COUNT = 5;
```

### Referencia Completa
Para más detalles, por favor consulta la [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html "Google Java Style Guide").
