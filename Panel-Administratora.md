Panel Administratora składa się z 3 podrzędnych list:

# Lista Zbanowanych Użytkowników

## Funkcjonalność
Widok prezentuje listę zbanowanych użytkowników w formie tabeli z możliwością paginacji i zarządzania banami.

### Elementy:
- **Tabela**:
  - Kolumny:
    - **Nickname**: Wyświetla pseudonim zbanowanego użytkownika.  
    - **Email**: Adres e-mail zbanowanego użytkownika.  
    - **Reason**: Powód zbanowania.  
    - **Date of Ban**: Data nałożenia bana (formatowana).  
    - **Banned Until**: Data wygaśnięcia bana (formatowana).  
    - **Admin Nickname**: Pseudonim administratora, który nałożył bana.  
    - **Actions**: Ikona umożliwiająca zdjęcie bana (odblokowanie użytkownika).  

- **Paginacja**:
  - Pozwala nawigować pomiędzy stronami tabeli.
  - Opcje liczby rekordów na stronę: 2, 5, 10, 15.
  - Liczba rekordów i strona są dynamicznie obsługiwane.

![Zrzut ekranu 2025-01-21 085257](https://github.com/user-attachments/assets/6494a19d-6169-41b1-8820-9d254cac74ec)

# Lista Zgłoszonych Użytkowników

## Funkcjonalność

Widok przedstawia listę zgłoszeń użytkowników, umożliwiając administratorowi przeglądanie szczegółów, podejmowanie działań oraz zarządzanie zgłoszeniami.

### Elementy:
- **Tabela**:
  - Kolumny:
    - **Report ID**: Unikalny identyfikator zgłoszenia.  
    - **Reported User Nickname**: Pseudonim zgłoszonego użytkownika.  
    - **Email**: Adres e-mail zgłoszonego użytkownika.  
    - **Reason**: Powód zgłoszenia.  
    - **Report Date**: Data zgłoszenia (formatowana).  
    - **Reporting User Nickname**: Pseudonim użytkownika zgłaszającego.  
    - **Actions**: Dostępne działania:
      - **Podgląd profilu** (ikona "eye").  
      - **Zbanowanie użytkownika** (ikona "lock").  
      - **Usunięcie zgłoszenia** (ikona "delete").  
![Zrzut ekranu 2025-01-21 085326](https://github.com/user-attachments/assets/e450d7e6-1d4f-4be7-a047-b3e8c4e3fd33)


# Lista nielubianych Wątków

## Funkcjonalność

Widok prezentuje listę nielubianych wątków, umożliwiając administratorowi przeglądanie i zarządzanie nimi.

### Elementy:
- **Tabela**:
  - Kolumny:
    - **Title**: Tytuł wątku.  
    - **Author**: Autor wątku.  
    - **Creation Date**: Data utworzenia wątku (formatowana).  
    - **Actions**: Dostępne działania:
      - **Usuń wątek** (ikona "delete").  
      - **Szczegóły wątku** (ikona "eye").  

![Zrzut ekranu 2025-01-21 085929](https://github.com/user-attachments/assets/f1916c86-20de-4c8d-a533-d2884363f601)

