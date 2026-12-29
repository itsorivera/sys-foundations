LESSON: Métricas avanzadas de modularidad y *connascence*, enfocadas en tu rol como arquitecto y acompañadas de ejemplos simples en Python.  

## Métricas de Robert C. Martin (El equilibrio estructural)
Más allá del acoplamiento básico, estas métricas te permiten evaluar la salud estructural de un módulo o componente:

### 1. Abstracción (*Abstractness* - $A$)
Mide la proporción de elementos abstractos (clases abstractas, interfaces) frente a elementos concretos (implementaciones) en un módulo.

$
A = \frac{\sum m_a}{\sum m_c + \sum m_a}
$

- **Valor cercano a 0:** Código puramente concreto (ej. todo en un solo método `main()`).
- **Valor cercano a 1:** Código excesivamente abstracto, difícil de entender y navegar.

```python
from abc import ABC, abstractmethod

# Elemento abstracto (ma = 1)
class PaymentProcessor(ABC):
    @abstractmethod
    def pay(self, amount: float):
        pass

# Elementos concretos (mc = 2)
class StripeProcessor(PaymentProcessor):
    def pay(self, amount: float):
        print(f"Pagando {amount} con Stripe")

class PayPalProcessor(PaymentProcessor):
    def pay(self, amount: float):
        print(f"Pagando {amount} con PayPal")

# Abstractness (A) = 1 / (2 + 1) = 0.33 (Un buen equilibrio)
```

### 2. Inestabilidad (*Instability* - $I$)
Mide la volatilidad de un módulo calculando la proporción de acoplamiento saliente (eferente, $C_e$) sobre el acoplamiento total ($C_e + C_a$).

$
I = \frac{C_e}{C_e + C_a}
$

- **$I = 0$ (Máxima estabilidad):** Nadie depende de mí? No, al revés: *yo no dependo de nadie* ($C_e = 0$), pero otros dependen de mí. Es difícil que me rompan.
- **$I = 1$ (Máxima inestabilidad):** Dependo de muchos módulos externos y nadie depende de mí. Cualquier cambio en mis dependencias puede romperme fácilmente.

```python
# Módulo con ALTA Inestabilidad (I cercano a 1)
# Depende de 3 módulos externos (Ce = 3), nadie depende de él (Ca = 0)
class OrderCheckout:
    def __init__(self, inventory, payment, email_service):
        self.inventory = inventory
        self.payment = payment
        self.email_service = email_service

    def complete_order(self):
        # Si cambia inventory, payment o email_service, OrderCheckout se rompe.
        pass
```

### 3. Distancia a la Secuencia Principal (*Distance from the Main Sequence* - $D$)
Combina las dos métricas anteriores para saber si un módulo está bien balanceado:

$
D = |A + I - 1|
$

- **Cerca de 0:** El módulo está en la "Secuencia Principal" (equilibrio saludable).
- **Zona de Dolor (*Zone of Pain*):** $A$ cercano a 0 e $I$ cercano a 0. Código muy concreto del que dependen muchos otros módulos. Es rígido, frágil y muy difícil de mantener.
- **Zona de Inutilidad (*Zone of Uselessness*):** $A$ cercano a 1 e $I$ cercano a 1. Código excesivamente abstracto que nadie usa.

---

## Connascence: Un vocabulario preciso para el acoplamiento
*Connascence* (acuñado por Meilir Page-Jones) no es una métrica numérica, sino un **lenguaje común** para describir *cómo* están acoplados dos componentes. Dos módulos son *connascent* si cambiar uno obliga a modificar el otro.

Se divide en dos grandes grupos:

### 1. Connascence Estática (En el código fuente)
Se detecta leyendo el código y es más fácil de refactorizar con herramientas modernas. De menor (mejor) a mayor (peor) fuerza:

- **De Nombre (*Name*):** Ambos componentes deben coincidir en el nombre de un método o variable. *(Es la más deseable y fácil de refactorizar).*
- **De Tipo (*Type*):** Deben coincidir en el tipo de dato esperado.
- **De Significado (*Meaning*):** Deben coincidir en el significado de un valor (ej. números mágicos como `1` para activo y `0` para inactivo).
- **De Posición (*Position*):** Deben coincidir en el orden exacto de los parámetros de una función.
- **De Algoritmo (*Algorithm*):** Deben usar exactamente el mismo algoritmo (ej. el mismo *hash* de seguridad en cliente y servidor).

```python
# ❌ Connascence of Meaning & Position (Acoplamiento fuerte/malo)
# El llamador debe saber que '1' significa Admin y recordar el orden exacto.
def create_user(name, role_id):
    if role_id == 1: 
        print(f"{name} es Admin")

create_user("Ana", 1)

# ✅ Refactorizado a Connascence of Name (Acoplamiento débil/bueno)
ADMIN_ROLE = "ADMIN"

def create_user_clean(*, name: str, role: str):
    if role == ADMIN_ROLE:
        print(f"{name} es Admin")

create_user_clean(name="Ana", role=ADMIN_ROLE)
```

### 2. Connascence Dinámica (En tiempo de ejecución)
Ocurre mientras el programa corre, es mucho más difícil de detectar y más peligrosa:

- **De Ejecución (*Execution*):** El orden en que se llaman los métodos importa (ej. llamar a `email.send()` antes de `email.set_subject()`).
- **De Tiempo (*Timing*):** El momento en que se ejecutan dos hilos importa (condiciones de carrera).
- **De Valores (*Values*):** Varios valores dependen entre sí y deben cambiar juntos (ej. actualizar una transacción en dos bases de datos distintas).
- **De Identidad (*Identity*):** Dos componentes deben referenciar exactamente a la misma instancia o estructura de datos compartida.

---

## Reglas de oro de Connascence para tu rol
Al hacer *code reviews* o diseñar componentes, aplica las dos reglas de Jim Weirich:

| **Regla** | **Qué significa en la práctica** |
| :--- | :--- |
| **Regla de Grado (*Rule of Degree*)** | Convierte formas fuertes de *connascence* en formas más débiles (ej. reemplaza valores mágicos por constantes con nombre, o parámetros posicionales por parámetros nombrados). |
| **Regla de Localidad (*Rule of Locality*)** | A medida que aumenta la distancia entre dos módulos (ej. distintos microservicios), debes usar formas de *connascence* cada vez más débiles. Un acoplamiento fuerte dentro de una misma clase es tolerable; entre módulos separados es un problema grave. |

Finalmente, recuerda que las métricas son herramientas de apoyo, no verdades absolutas: una métrica como la Complejidad Ciclomática no distingue entre complejidad *esencial* (el negocio es difícil) y *accidental* (el código está mal hecho). Tu criterio como arquitecto sigue siendo insustituible para interpretar los números.