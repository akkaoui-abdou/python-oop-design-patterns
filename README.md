## POO Design Pattern

écrire un code en python avec les principes de la POO, design pattern:
permettant de pendre en considération le type d'opération que ça soit (calculer les nombres premier, les nombres paires,..)



Pour ce type de problème, le **Design Pattern Strategy** est le plus adapté.

L'idée est simple :

* chaque opération (nombres premiers, nombres pairs, nombres impairs, etc.) est encapsulée dans une classe ;
* le programme principal ne connaît pas les détails de l'algorithme ;
* il suffit d'ajouter une nouvelle stratégie pour ajouter une nouvelle opération, sans modifier le code existant (**Open/Closed Principle** du SOLID).

## Architecture

```text
                    +----------------------+
                    |   NumberProcessor    |
                    +----------------------+
                    | strategy             |
                    +----------------------+
                              |
                              |
                 +------------+-------------+
                 |                          |
       NumberStrategy (ABC)        <<Interface>>
                 |
      ------------------------------
      |            |               |
PrimeStrategy PairStrategy OddStrategy
```

---

# Code Python

```python
from abc import ABC, abstractmethod
from math import sqrt


# ==========================
# Interface Strategy
# ==========================
class NumberStrategy(ABC):

    @abstractmethod
    def execute(self, numbers: list[int]) -> list[int]:
        pass


# ==========================
# Stratégie : nombres premiers
# ==========================
class PrimeStrategy(NumberStrategy):

    @staticmethod
    def is_prime(n: int) -> bool:
        if n < 2:
            return False

        for i in range(2, int(sqrt(n)) + 1):
            if n % i == 0:
                return False

        return True

    def execute(self, numbers: list[int]) -> list[int]:
        return [n for n in numbers if self.is_prime(n)]


# ==========================
# Stratégie : nombres pairs
# ==========================
class EvenStrategy(NumberStrategy):

    def execute(self, numbers: list[int]) -> list[int]:
        return [n for n in numbers if n % 2 == 0]


# ==========================
# Stratégie : nombres impairs
# ==========================
class OddStrategy(NumberStrategy):

    def execute(self, numbers: list[int]) -> list[int]:
        return [n for n in numbers if n % 2 != 0]


# ==========================
# Stratégie : multiples de 3
# ==========================
class MultipleOfThreeStrategy(NumberStrategy):

    def execute(self, numbers: list[int]) -> list[int]:
        return [n for n in numbers if n % 3 == 0]


# ==========================
# Context
# ==========================
class NumberProcessor:

    def __init__(self, strategy: NumberStrategy):
        self.strategy = strategy

    def set_strategy(self, strategy: NumberStrategy):
        self.strategy = strategy

    def process(self, numbers: list[int]) -> list[int]:
        return self.strategy.execute(numbers)


# ==========================
# Utilisation
# ==========================
if __name__ == "__main__":

    numbers = list(range(1, 31))

    processor = NumberProcessor(PrimeStrategy())

    print("Premiers :", processor.process(numbers))

    processor.set_strategy(EvenStrategy())
    print("Pairs :", processor.process(numbers))

    processor.set_strategy(OddStrategy())
    print("Impairs :", processor.process(numbers))

    processor.set_strategy(MultipleOfThreeStrategy())
    print("Multiples de 3 :", processor.process(numbers))
```

---

## Résultat

```text
Premiers : [2, 3, 5, 7, 11, 13, 17, 19, 23, 29]

Pairs : [2, 4, 6, 8, 10, 12, 14, 16, 18, 20, 22, 24, 26, 28, 30]

Impairs : [1, 3, 5, 7, 9, 11, 13, 15, 17, 19, 21, 23, 25, 27, 29]

Multiples de 3 : [3, 6, 9, 12, 15, 18, 21, 24, 27, 30]
```

---

# Pourquoi cette architecture est-elle bonne ?

### ✅ Respect du principe SRP (Single Responsibility)

Chaque classe a une seule responsabilité.

```text
PrimeStrategy
    ↓
Calcul des nombres premiers uniquement

EvenStrategy
    ↓
Calcul des nombres pairs uniquement
```

---

### ✅ Respect du principe OCP (Open Closed Principle)

Si demain on souhaite ajouter les nombres de Fibonacci :

```python
class FibonacciStrategy(NumberStrategy):

    def execute(self, numbers):
        return [n for n in numbers if self.is_fibonacci(n)]

    @staticmethod
    def is_fibonacci(n):
        import math

        def is_perfect_square(x):
            s = int(math.sqrt(x))
            return s * s == x

        return (
            is_perfect_square(5 * n * n + 4)
            or is_perfect_square(5 * n * n - 4)
        )
```

Il suffit ensuite de l'utiliser :

```python
processor.set_strategy(FibonacciStrategy())
print(processor.process(numbers))
```

Aucune autre classe n'est modifiée.

---

### ✅ Respect du principe DIP (Dependency Inversion Principle)

Le `NumberProcessor` dépend de l'abstraction `NumberStrategy` et non des implémentations concrètes.

```python
class NumberProcessor:

    def __init__(self, strategy: NumberStrategy):
        self.strategy = strategy
```

Ainsi, `NumberProcessor` peut fonctionner avec n'importe quelle stratégie conforme à l'interface.

---

# Variante plus évolutive : Factory + Strategy

Si le type d'opération provient d'une API, d'un fichier de configuration ou d'une saisie utilisateur, on peut ajouter une **Factory** pour créer automatiquement la bonne stratégie.

```python
class StrategyFactory:

    _strategies = {
        "prime": PrimeStrategy,
        "even": EvenStrategy,
        "odd": OddStrategy,
        "multiple3": MultipleOfThreeStrategy,
    }

    @classmethod
    def create(cls, operation: str) -> NumberStrategy:
        strategy_class = cls._strategies.get(operation)

        if strategy_class is None:
            raise ValueError(f"Opération inconnue : {operation}")

        return strategy_class()
```

Utilisation :

```python
numbers = list(range(1, 31))

operation = "prime"  # Peut provenir d'une API, CLI, fichier, etc.

strategy = StrategyFactory.create(operation)

processor = NumberProcessor(strategy)

result = processor.process(numbers)

print(result)
```

Cette combinaison **Strategy + Factory** est très utilisée dans les applications professionnelles, car elle permet d'ajouter de nouveaux traitements sans modifier le code existant, tout en gardant une architecture claire, testable et conforme aux principes SOLID.
