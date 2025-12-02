Aquí tienes el **README.md** en formato **Markdown** para el proyecto del **Patrón de Diseño Bridge** en Java con Maven:

---

```markdown
# 🎨 Patrón de Diseño Bridge — Ejemplo en Java (Maven)

Este proyecto implementa el **Patrón de Diseño Bridge**, cuyo propósito es **separar una abstracción de su implementación**, permitiendo que ambas evolucionen de manera independiente.

El ejemplo usa:

- **Formas (abstracción)**: Círculo, Cuadrado  
- **Colores (implementación)**: Rojo, Azul  

Esto evita crear clases redundantes como `CirculoRojo`, `CirculoAzul`, `CuadradoRojo`, etc.

---

## 📘 ¿Qué es el Patrón Bridge?

Bridge permite:

- Desacoplar abstracción ↔ implementación  
- Extender colores sin afectar formas  
- Extender formas sin afectar colores  
- Combinar libremente ambas jerarquías

Es ideal cuando quieres **evitar explosión de clases** por múltiples combinaciones.

---

## 📁 Estructura del Proyecto

```

bridge-pattern/
│
├── pom.xml
└── src
└── main
└── java
└── org
└── example
├── Main.java
├── bridge
│   ├── Color.java
│   ├── Rojo.java
│   ├── Azul.java
│   ├── Forma.java
│   ├── Circulo.java
│   └── Cuadrado.java

````

---

## 🔧 Clases Principales

### 1. `Color` (Implementación)
Define cómo se representa el color.

```java
public interface Color {
    String pintar();
}
````

### 2. Colores concretos

* `Rojo`
* `Azul`

Ambos implementan el método `pintar()`.

---

### 3. `Forma` (Abstracción)

Contiene una referencia a **Color**:

```java
protected Color color;
```

Y un método abstracto `dibujar()`.

Esto permite combinar dinámicamente forma + color.

---

### 4. Formas concretas

* `Circulo`
* `Cuadrado`

Cada forma implementa `dibujar()` usando el color recibido por composición.

---

## ▶️ Ejemplo de uso (Main)

```java
Forma circuloRojo = new Circulo(new Rojo());
Forma cuadradoAzul = new Cuadrado(new Azul());
Forma circuloAzul = new Circulo(new Azul());

circuloRojo.dibujar();
cuadradoAzul.dibujar();
circuloAzul.dibujar();
```

---

## 🖨️ Output esperado

```
Dibujando un círculo de color rojo
Dibujando un cuadrado de color azul
Dibujando un círculo de color azul
```

---

## 🚀 ¿Cuándo usar Bridge?

Usa Bridge cuando:

* Necesitas combinar diferentes implementaciones con diferentes abstracciones.
* Deseas evitar herencia múltiple o duplicación de clases.
* Quieres permitir extensiones independientes entre jerarquías.
* Modelas comportamientos que pueden cambiar dinámicamente.

---

## 📄 Licencia

Libre uso con fines educativos.