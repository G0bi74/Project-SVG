# Projekt SVG

## Opis projektu

Ten projekt został stworzony jako zadanie mające na celu rozwinięcie umiejętności programowania obiektowego w języku Java. Aplikacja demonstruje praktyczne zastosowanie wzorców projektowych oraz technik programowania poprzez generowanie grafiki wektorowej SVG.

## Co zawiera repozytorium?

Projekt zawiera implementację generatora grafiki SVG napisanego w Javie, który wykorzystuje zaawansowane wzorce projektowe:

### Główne komponenty:

- **Shape (interfejs)** - podstawowy interfejs dla wszystkich kształtów SVG
- **Polygon** - implementacja wielokątów
- **Ellipse** - implementacja elips
- **Vec2** - klasa reprezentująca wektory 2D
- **SvgScene** - klasa zarządzająca sceną SVG (wzorzec Singleton)

### Wzorce projektowe:

1. **Decorator Pattern (Wzorzec Dekorator)**:
   - `ShapeDecorator` - bazowy dekorator kształtów
   - `SolidFillShapeDecorator` - dodaje wypełnienie kolorem
   - `StrokeShapeDecorator` - dodaje obramowanie
   - `TransformationDecorator` - dodaje transformacje geometryczne

2. **Builder Pattern (Wzorzec Budowniczy)**:
   - Implementacja w klasie `TransformationDecorator.Builder`
   - Umożliwia łatwe łączenie transformacji (translate, rotate, scale)

3. **Singleton Pattern (Wzorzec Singleton)**:
   - Implementacja w klasie `SvgScene`
   - Zapewnia jedną instancję sceny w całej aplikacji

### Struktura katalogów:

```
Project-SVG/
├── src/
│   ├── Main.java                      # Punkt wejścia aplikacji
│   ├── Shape.java                     # Interfejs kształtów
│   ├── Polygon.java                   # Klasa wielokąta
│   ├── Ellipse.java                   # Klasa elipsy
│   ├── Vec2.java                      # Wektor 2D
│   ├── ShapeDecorator.java           # Bazowy dekorator
│   ├── SolidFillShapeDecorator.java  # Dekorator wypełnienia
│   ├── StrokeShapeDecorator.java     # Dekorator obramowania
│   ├── TransformationDecorator.java  # Dekorator transformacji
│   ├── SvgScene.java                 # Zarządzanie sceną
│   └── ...
├── out.html                           # Wygenerowany plik SVG
└── README.md                          # Ten plik
```

## Przykład użycia

Program tworzy kształty SVG i zapisuje je do pliku HTML:

```java
// Utworzenie wielokąta z wypełnieniem i obramowaniem
Shape polygon = new Polygon(new Vec2[]{
    new Vec2(200,100),
    new Vec2(200,200),
    new Vec2(300,100),
});
polygon = new SolidFillShapeDecorator(polygon, "green");
polygon = new StrokeShapeDecorator(polygon, "blue", 3);

// Utworzenie elipsy z transformacjami
Shape ellipse = new Ellipse(new Vec2(100, 400), 50, 100);
Shape transformedEllipse = new TransformationDecorator.Builder(
        new SolidFillShapeDecorator(ellipse, "red"))
    .rotate(-25, new Vec2(0, 0))
    .translate(new Vec2(20, 20))
    .scale(new Vec2(1.5, 1.5))
    .build();

// Dodanie kształtów do sceny i zapis
SvgScene scene = SvgScene.getInstance();
scene.addShape(polygon);
scene.addShape(transformedEllipse);
scene.save("./out.html");
```

## Uruchomienie projektu

1. Skompiluj pliki Java:
   ```bash
   javac src/*.java
   ```

2. Uruchom program:
   ```bash
   java -cp src Main
   ```

3. Otwórz wygenerowany plik `out.html` w przeglądarce, aby zobaczyć wynik.

## Technologie

- **Język programowania**: Java
- **Format wyjściowy**: SVG (Scalable Vector Graphics) w HTML

## Cel edukacyjny

Projekt został stworzony w celach edukacyjnych, aby:
- Praktycznie zastosować wzorce projektowe (Decorator, Builder, Singleton)
- Rozwinąć umiejętności programowania obiektowego
- Poznać generowanie grafiki wektorowej SVG
- Nauczyć się strukturyzacji kodu w większych projektach
