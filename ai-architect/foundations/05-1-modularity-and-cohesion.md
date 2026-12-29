LESSON: Métricas de **cohesión y acoplamiento** como las herramientas de arquitectura para medir si reglas de diseño de ingenieria (SOLID x ej) se están cumpliendo a nivel estructural en todo el sistema.

## El principio organizador de la modularidad
La modularidad es la agrupación lógica de código relacionado (clases, funciones, paquetes o *namespaces*). No implica necesariamente una separación física, sino una organización conceptual.

- **Entropía del software:** Al igual que en la física, los sistemas de software tienden naturalmente al desorden (entropía). Como arquitecto, debes invertir energía constante para mantener la solidez estructural del sistema; el orden no ocurre por accidente.
- **Característica implícita:** Casi ningún cliente pide explícitamente "buena modularidad" en los requisitos, pero es indispensable para que la base de código sea sostenible a largo plazo.

---

## Modularidad vs. Granularidad
Es común confundir ambos términos, pero para un arquitecto la diferencia es crítica:

- **Modularidad:** Es la acción de dividir un sistema en piezas más pequeñas y lógicas (por ejemplo, pasar de un monolito en capas a microservicios).
- **Granularidad:** Se refiere al **tamaño** de esas piezas.

Como advierte Mark Richards: *"Abraza la modularidad, pero ten cuidado con la granularidad"*. Si defines una granularidad incorrecta (servicios demasiado pequeños o mal delimitados), generarás un acoplamiento excesivo que desemboca en antipatrones graves como *Spaghetti Architecture*, *Distributed Monoliths* o la *Big Ball of Distributed Mud*.

---

## Métricas para medir la modularidad
Para evaluar si un sistema está bien modularizado, los arquitectos utilizan métricas independientes del lenguaje. Esta lectura profundiza en dos fundamentales: **Cohesión** y **Acoplamiento**.

### 1. Cohesión (Cohesion)
Mide qué tan relacionadas están las partes dentro de un mismo módulo. Un módulo ideal tiene alta cohesión: todo lo que necesita para funcionar está junto. Dividir un módulo altamente cohesivo solo aumenta el acoplamiento innecesario y reduce la legibilidad.

La cohesión se clasifica de mejor a peor:
1. **Funcional (Ideal):** Todas las partes están relacionadas y el módulo es autosuficiente.
2. **Secuencial:** La salida de un módulo es la entrada del siguiente.
3. **Comunicacional:** Dos módulos operan sobre la misma información o contribuyen a una misma salida (ej. guardar en BD y enviar un correo).
4. **Procedural:** Deben ejecutarse en un orden específico.
5. **Temporal:** Se agrupan porque ocurren al mismo tiempo (ej. tareas de inicialización del sistema).
6. **Lógica:** Se agrupan por similitud lógica pero hacen cosas distintas (ej. clases utilitarias como `StringUtils`).
7. **Coincidental (Peor):** Elementos sin relación alguna agrupados en el mismo archivo.

**Métrica LCOM (*Lack of Cohesion in Methods*):**
Es una herramienta estructural que mide la falta de cohesión en una clase contando cuántos métodos no comparten campos en común. Un puntaje LCOM alto te alerta sobre clases que están acopladas incidentalmente y deberían dividirse. *Limitación:* LCOM solo mide estructura, no puede saber si las piezas tienen sentido lógico juntas (el "por qué" sigue siendo tu trabajo).

### 2. Acoplamiento (Coupling)
A diferencia de la cohesión, el acoplamiento es más preciso y se puede analizar matemáticamente mediante grafos de llamadas. Se mide en dos direcciones:

- **Acoplamiento Aferente (*Afferent Coupling*):** Número de conexiones **entrantes** hacia un artefacto de código (quiénes dependen de mí).
- **Acoplamiento Eferente (*Eferent Coupling*):** Número de conexiones **salientes** hacia otros artefactos (de quiénes dependo yo). *(Regla mnemotécnica: **E**fferent = **E**xit / Salida).*

---

## Resumen para la toma de decisiones
Al diseñar o refactorizar módulos, tu análisis de *trade-offs* debe responder preguntas como estas:

| **Concepto** | **Qué debes vigilar como arquitecto** | **Riesgo si se ignora** |
| :--- | :--- | :--- |
| **Granularidad** | El tamaño adecuado de los servicios o módulos. | Monolitos distribuidos y alto acoplamiento en red. |
| **Cohesión** | Que las funciones agrupadas realmente pertenezcan juntas. | Clases utilitarias gigantes o módulos difíciles de mantener. |
| **Acoplamiento (Aferente/Eferente)** | Cuántas dependencias entran y salen de cada componente. | Efecto dominó ante cambios y baja reutilización de paquetes. |

Dominar estas métricas te permite justificar reestructuraciones, detectar clases problemáticas antes de migrar arquitecturas y mantener bajo control la complejidad del sistema.

---
---

La modularidad, la cohesión y el acoplamiento están directamente relacionados con los principios **SOLID**. SOLID puede verse como un conjunto de reglas prácticas diseñadas específicamente para lograr **alta cohesión** y **bajo acoplamiento** a nivel de clases y módulos.

---

## Relación directa con los principios SOLID

### 1. Cohesión y el Principio de Responsabilidad Única (SRP)
El **SRP** (*Single Responsibility Principle*) establece que una clase o módulo debe tener una única razón para cambiar. 
- Cuando un módulo tiene **alta cohesión funcional**, todas sus partes trabajan juntas para cumplir un mismo propósito.
- Cuando un módulo tiene **baja cohesión** (como una clase utilitaria gigante o un módulo que mezcla lógica de clientes con lógica de pedidos), está violando el SRP. La métrica **LCOM** que vimos en la lectura es, en la práctica, una forma matemática de detectar violaciones al SRP.

### 2. Acoplamiento y los principios DIP e ISP
El **Acoplamiento** mide qué tanto dependen los módulos entre sí. Aquí entran en juego dos principios:
- **Principio de Inversión de Dependencias (DIP):** Al establecer que los módulos de alto nivel no deben depender de los de bajo nivel, sino de abstracciones (interfaces), estás controlando el **acoplamiento eferente** (tus dependencias salientes), asegurando que dependas de contratos estables y no de implementaciones volátiles.
- **Principio de Segregación de Interfaces (ISP):** Al dividir interfaces grandes en otras más pequeñas y específicas, evitas que los clientes dependan de métodos que no usan, reduciendo el **acoplamiento innecesario** entre módulos.

---

## Ejemplo práctico en código

Veamos ambos conceptos ilustrados con un ejemplo sencillo en código (usando sintaxis tipo TypeScript/Java).

### Parte A: Cohesión (Baja vs. Alta)

Imagina una clase que maneja pedidos, pero también se encarga de formatear fechas y enviar correos electrónicos.

```typescript
// ❌ BAJA COHESIÓN (Viola el SRP)
// Esta clase mezcla lógica de negocio, envío de correos y utilidades de texto.
class OrderManager {
  calculateTotal(items: number[]): number {
    return items.reduce((a, b) => a + b, 0);
  }

  sendConfirmationEmail(email: string): void {
    // Lógica SMTP para enviar correo...
  }

  formatDateToSpanish(date: Date): string {
    // Lógica de formateo de fechas...
    return date.toLocaleDateString('es-ES');
  }
}
```

Para lograr **alta cohesión**, agrupamos únicamente lo que pertenece al mismo dominio lógico:

```typescript
// ✅ ALTA COHESIÓN (Cumple con el SRP)
// Cada clase tiene una única responsabilidad clara y sus métodos están relacionados.
class OrderService {
  calculateTotal(items: number[]): number {
    return items.reduce((a, b) => a + b, 0);
  }
}

class EmailService {
  sendConfirmationEmail(email: string): void {
    // Lógica SMTP...
  }
}
```

---

### Parte B: Acoplamiento Aferente y Eferente

Ahora analicemos el acoplamiento tomando como punto de referencia a `OrderService`.

```typescript
// --- Módulos que DEPENDEN de OrderService (Acoplamiento Aferente) ---

class OrderController {
  constructor(private orderService: OrderService) {} // 1. Conexión entrante
  // ...
}

class BillingService {
  constructor(private orderService: OrderService) {} // 2. Conexión entrante
  // ...
}

// --- El módulo analizado ---

class OrderService {
  // Módulos de los que OrderService DEPENDE (Acoplamiento Eferente)
  constructor(
    private repository: OrderRepository, // 1. Conexión saliente
    private paymentGateway: PaymentGateway // 2. Conexión saliente
  ) {}

  processOrder(items: number[]) {
    const total = items.reduce((a, b) => a + b, 0);
    this.paymentGateway.charge(total);
    this.repository.save(total);
  }
}
```

Si medimos el acoplamiento desde la perspectiva de `OrderService`:
- **Acoplamiento Aferente (Entrante) = 2:** Hay dos clases (`OrderController` y `BillingService`) que dependen de `OrderService`. Si cambias la firma de un método en `OrderService`, impactarás a estos dos módulos.
- **Acoplamiento Eferente (Saliente) = 2:** `OrderService` depende de dos clases externas (`OrderRepository` y `PaymentGateway`) para hacer su trabajo. Si alguna de ellas falla o cambia, `OrderService` se verá afectado.

En resumen, mientras **SOLID** te da las reglas de diseño orientadas a objetos para escribir código limpio, las métricas de **cohesión y acoplamiento** te dan las herramientas de arquitectura para medir si esas reglas se están cumpliendo a nivel estructural en todo el sistema.