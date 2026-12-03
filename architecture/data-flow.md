# Przepływy danych (Data Flows)

Dokument opisuje kluczowe procesy przepływu danych w systemie **Greedy student**. Architektura rozdziela synchroniczną ścieżkę obsługi użytkownika (wymagającą niskich opóźnień) od asynchronicznej ścieżki pozyskiwania, geokodowania i weryfikacji ofert przez agenta w tle.

---

## 1. Wyszukiwanie i filtrowanie zniżek przez studenta (Ścieżka synchroniczna)

Proces ten realizuje obsługę interaktywnej mapy w czasie rzeczywistym, uwzględniając bieżącą lokalizację studenta oraz wybrane kryteria filtrowania (kategoria miejsca, odległość od wydziału, minimalny procent zniżki).

### Diagram sekwencji

```mermaid
sequenceDiagram
    autonumber
    actor Student
    participant FE as Aplikacja Kliencka (Frontend)
    participant Maps as Dostawca Map Zewnętrznych
    participant API as Backend API
    participant DB as Baza Danych Przestrzennych

    Student->>FE: Otwiera aplikację i udostępnia lokalizację GPS
    FE->>Maps: Pobiera kafelki mapy dla obszaru kampusu
    Maps-->>FE: Zwraca warstwę wizualną mapy

    Student->>FE: Ustawia filtry
    FE->>API: Wysyła zapytanie z parametrami
    
    activate API
    API->>DB: Zapytanie przestrzenne + filtrowanie po kategorii i zniżce
    activate DB
    DB-->>API: Lista pasujących lokali wraz z obliczonym dystansem
    deactivate DB

    API->>API: Sortowanie i dobór rekomendacji kontekstowych
    API-->>FE: Wysyła JSON z ofertami, współrzędnymi i rekomendacjami
    deactivate API

    FE-->>Student: Renderuje pinezki na mapie i wyróżnia najlepsze oferty
```

### Etapy przepływu
1. **Inicjalizacja widoku:** Przeglądarka pobiera aktualne współrzędne GPS użytkownika oraz ładuje podkład mapowy bezpośrednio od zewnętrznego dostawcy kafelków, odciążając serwer aplikacji.
2. **Parametryzacja zapytania:** Wybór filtrów (kategoria: *restauracje, kawiarnie, bary, muzea*, odległość od wybranego wydziału lub własnej pozycji, wysokość zniżki) buduje zapytanie HTTP `GET` kierowane do Backend API.
3. **Przetwarzanie przestrzenne:** Backend wykonuje zapytanie wykorzystujące indeksy geograficzne w bazie danych, filtrując wyłącznie aktywne i zweryfikowane oferty mieszczące się w zadanym promieniu.
4. **Rekomendacja kontekstowa:** Na podstawie pory dnia (np. pora obiadowa lub krótka przerwa między zajęciami) oraz bliskości, API oznacza wybrane oferty jako polecane i zwraca ustrukturyzowaną odpowiedź JSON.

---

## 2. Pozyskiwanie i weryfikacja nowych ofert (Ścieżka asynchroniczna)

Proces ten odpowiada za automatyczne zasilanie mapy aktualnymi promocjami studenckimi bez wpływu na wydajność interfejsu użytkownika.

### Diagram sekwencji

```mermaid
sequenceDiagram
    autonumber
    participant Scheduler as Harmonogram (Cron)
    participant Agent as Agent Zniżek (Worker)
    participant Web as Źródła Internetowe
    participant Geo as Usługa Geokodowania
    participant API as Backend API
    participant DB as Baza Danych Przestrzennych

    Scheduler->>Agent: Uruchamia cykliczne skanowanie źródeł
    activate Agent
    
    Agent->>Web: Pobiera treści ze stron lokali, mediów społecznościowych i portali studenckich
    Web-->>Agent: Surowe dane (HTML / tekst / ogłoszenia)

    Agent->>Agent: Ekstrakcja parametrów (nazwa, adres, kategoria, % zniżki, warunki)
    Agent->>Agent: Weryfikacja wiarygodności i odsianie nieaktualnych wpisów

    alt Oferta przeszła weryfikację
        Agent->>Geo: Zapytanie o współrzędne dla adresu lokalu
        Geo-->>Agent: Zwraca szerokość i długość geograficzną (lat, lng)

        Agent->>API: wysyła payload zweryfikowanej oferty + klucz API
        activate API
        API->>DB: Sprawdzenie duplikatów (nazwa + współrzędne)
        
        alt Nowa oferta lub aktualizacja zniżki
            API->>DB: INSERT / UPDATE rekordu oferty ze statusem ACTIVE
            DB-->>API: Potwierdzenie zapisu
            API-->>Agent: HTTP 201 Created
        else Duplikat bez zmian
            API-->>Agent: HTTP 200 OK (zignorowano / odświeżono datę weryfikacji)
        end
        deactivate API
    else Oferta odrzucona (brak zniżki studenckiej lub niepełne dane)
        Agent->>Agent: Loguje odrzucenie do celów audytowych
    end
    deactivate Agent
```

### Etapy przepływu
1. **Zbieranie danych:** Agent uruchamiany cyklicznie przeszukuje zdefiniowane źródła internetowe w poszukiwaniu wzmianek o zniżkach dla studentów.
2. **Ekstrakcja i walidacja:** Z nieustrukturyzowanego tekstu wydobywane są kluczowe atrybuty oferty. Agent weryfikuje, czy promocja faktycznie dotyczy studentów (np. wymóg ważnej legitymacji) oraz czy nie wygasła.
3. **Geokodowanie:** Adres lokalu jest zamieniany na współrzędne geograficzne (`lat`, `lng`), co umożliwia późniejsze wyświetlanie punktu na mapie i obliczanie odległości od wydziałów.
4. **Bezpieczny zapis przez API:** Agent nie ma bezpośredniego dostępu do bazy danych — przesyła dane przez wewnętrzny, uwierzytelniony endpoint `POST /internal/offers`. Backend odpowiada za deduplikację wpisów oraz atomowy zapis w bazie danych.

---