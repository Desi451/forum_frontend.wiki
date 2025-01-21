# Widok Listy Wątków

## Funkcjonalność

Ten widok umożliwia użytkownikowi przeglądanie, wyszukiwanie oraz subskrybowanie wątków.

### Elementy:

#### 1. **Pole wyszukiwania**:
- Użytkownik może wprowadzić zapytanie w polu wyszukiwania.
- Po każdej zmianie tekstu w polu uruchamiana jest funkcja która wyszukuje po wpisaniu przynajmniej 2 znaków.

#### 2. **Lista wątków**:
- **Nagłówek wątku**:
  - Miniatura obrazu (lub domyślna, jeśli brak obrazu).
  - Tytuł wątku.
  - Informacje o autorze wątku (pseudonim, link do profilu) oraz data utworzenia wątku.
  - Przełącznik subskrypcji (`mat-slide-toggle`), który umożliwia użytkownikowi subskrybowanie lub rezygnację z subskrypcji wątku.

- **Treść wątku**:
  - Krótki opis wątku.
  - Sekcja tagów wyświetlająca przypisane tagi w formacie `#tag`.
  - Przycisk **"Details"**, który umożliwia przejście do szczegółowych informacji o wątku.

#### 3. **Paginacja**:
- Komponent `mat-paginator` obsługuje paginację.
- Pozwala użytkownikowi nawigować między stronami listy wątków, zmieniać liczbę wyświetlanych elementów na stronie.

![Zrzut ekranu 2025-01-21 082052](https://github.com/user-attachments/assets/b747c596-ba76-4951-996e-8851f69a2fc6)


# Widok Szczegółów Wątku

## Funkcjonalność

Ten widok umożliwia użytkownikowi przeglądanie szczegółów wątku, w tym zdjęć, tagów oraz komentowanie i ocenianie wątku. Dodatkowo obsługuje wyświetlanie subwątków (jeśli istnieją).

### Elementy:

#### 1. **Nagłówek Wątku**:
- **Miniatura wątku**: Obrazek w tle, który może być dynamicznie zmieniany w zależności od dostępnych obrazów w `data.images`. W przypadku braku obrazu używany jest obraz domyślny.
- **Tytuł wątku**: Wyświetlany w `mat-card-title`.
- **Informacje o autorze**: Pseudonim autora i data utworzenia wątku. Pseudonim jest linkiem prowadzącym do profilu autora.

#### 2. **Treść wątku**:
- **Opis wątku**: Krótki opis wątku, wyświetlany w `mat-card-content`.
- **Tagi**: Tagi przypisane do wątku wyświetlane w formie `#tag`. Tagi nie są widoczne, jeśli wątek jest subwątkiem.
  
#### 3. **Zarządzanie zdjęciami wątku**:
- Jeśli wątek ma więcej niż jedno zdjęcie, użytkownik ma możliwość przełączania między obrazami za pomocą przycisków **"Previous"** i **"Next"**. Obrazy wyświetlane są w ramach komponentu `mat-card`.
  
#### 4. **Akcje na wątku**:
- **Komentowanie**: Użytkownik może kliknąć przycisk **"Comment"**, aby dodać komentarz do wątku.
- **Lubię/nie lubię**: Użytkownik może ocenić wątek za pomocą przycisków **thumb_up** (lubię) i **thumb_down** (nie lubię). Te przyciski są widoczne tylko, jeśli wątek nie jest subwątkiem.
- **Subwątki**: Jeśli wątek zawiera subwątki, wyświetlany jest przycisk umożliwiający rozwinięcie ich listy (przycisk z ikoną **arrow_downward**).
  
#### 5. **Subwątki**:
- Subwątki są widoczne, jeśli zostały zdefiniowane w `data.subthreads`. Można je rozwijać klikając na odpowiedni przycisk. Subwątki są wyświetlane w ramach komponentu `app-thread`.

![Zrzut ekranu 2025-01-21 082401](https://github.com/user-attachments/assets/7a85d944-aacd-4b31-a958-899f874541fe)


# Widok Tworzenia i Edytowania Wątku

## Funkcjonalność

Ten widok umożliwia zarówno tworzenie nowych wątków, jak i edytowanie istniejących. Formularz składa się z kilku pól, które pozwalają użytkownikowi wprowadzić tytuł, opis, tagi oraz załadować zdjęcia do wątku. Zawiera także funkcjonalność umożliwiającą edycję wątku, gdy użytkownik chce zaktualizować istniejący post.

### Elementy:

#### 1. **Nagłówek Formularza**:
- **Tytuł formularza**: z ikoną **create** (lub **edit**, w zależności od trybu). Informuje użytkownika, czy formularz służy do tworzenia nowego wątku, czy edytowania istniejącego.

#### 2. **Formularz Tworzenia i Edytowania Wątku**:
- Formularz jest oparty na `formGroup`, co umożliwia walidację danych przed ich wysłaniem.
- W przypadku edytowania istniejącego wątku, formularz jest wypełniany danymi z wybranego wątku, co pozwala użytkownikowi łatwo zaktualizować tytuł, opis, tagi i zdjęcia.
  
#### 3. **Pola Formularza**:
- **Tytuł wątku**: Użytkownik wprowadza tytuł wątku w polu tekstowym, które jest wymagane do wypełnienia. W trybie edycji pole to jest wstępnie wypełnione tytułem wątku, który użytkownik edytuje.
- **Opis wątku**: Użytkownik może wpisać lub zaktualizować opis wątku w polu, które jest również wymagane. Podobnie jak w przypadku tytułu, w trybie edycji pole to jest wstępnie wypełnione istniejącym opisem.
  
#### 4. **Ładowanie zdjęć**:
- Użytkownik ma możliwość załadowania wielu zdjęć do wątku. W trybie edycji użytkownik widzi już załadowane zdjęcia, które może zmienić, dodać nowe lub usunąć istniejące. Pole do wyboru plików umożliwia wybór plików za pomocą przycisku lub przeciągania.
  
#### 5. **Tagi wątku**:
- Użytkownik może dodać tagi do wątku, które będą oddzielone przecinkami. W przypadku edytowania wątku, pola tagów są wstępnie wypełnione już istniejącymi tagami, które użytkownik może modyfikować.

#### 6. **Przycisk Zatwierdzenia**:
- Po wypełnieniu formularza użytkownik może zatwierdzić dane, klikając przycisk **Submit**. Przycisk jest aktywowany tylko wtedy, gdy formularz jest poprawnie wypełniony (tj. wszystkie wymagane pola są wypełnione). W trybie edycji przycisk będzie oznaczał zapisanie wprowadzonych zmian do istniejącego wątku.

![image](https://github.com/user-attachments/assets/1d11e1b6-6c70-44f8-aaf8-a3dd2d2b75ca)
