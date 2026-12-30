# Pomoc

[Dictofon · HTML](https://artemleonich.github.io/dictofon-support/pl/support.html)

Włącz dyktowanie offline, wczytaj wiadomość głosową, sprawdź wymagania pamięci dla podsumowań i skontaktuj się z zespołem Dictofon.

[Jak znaleźć słowo w nagraniu spotkania](https://artemleonich.github.io/dictofon-support/pl/support.html#find)

[Jak wyeksportować napisy SRT lub VTT](https://artemleonich.github.io/dictofon-support/pl/support.html#captions) · [Co synchronizuje iCloud?](https://artemleonich.github.io/dictofon-support/pl/privacy.html#icloud)

## Klawiatura głosowa

W Ustawieniach → Ogólne → Klawiatura → Klawiatury dodaj Dictofon i zezwól na pełny dostęp. Uruchom sesję w Dictofonie i wybierz klawiaturę globusem w komunikatorze. Spróbuj w Notatkach, jeśli chronione pole lub aplikacja blokuje klawiatury zewnętrzne. Zatrzymaj sesję po dyktowaniu.

Wersja testowa · 3.3.0 (35) W Dictofon 3.3.0 zezwól na dostęp do mikrofonu i aktywności na żywo. Przy wyłączonej blokadzie aplikacji dodaj Dictate Anywhere do centrum sterowania. Wybierz klawiaturę Dictofon w rozmowie, uruchom funkcję i zamknij centrum sterowania. Poczekaj na rozpoczęcie nasłuchiwania. Rób krótkie przerwy między zdaniami i na koniec stuknij Stop.

## Wymagania

iOS lub iPadOS 26 i nowsze. Interfejs po angielsku, rosyjsku i chińsku uproszczonym. 25 języków europejskich offline. Kilka GB miejsca oraz około 630 MB na opcjonalny pakiet. Lokalne podsumowania i czat wymagają 8 GB RAM lub więcej i otwartej aplikacji.

W aplikacji Dictofon na Apple Watch stuknij przycisk nagrywania, aby rozpocząć, a następnie stuknij go ponownie, aby zakończyć. Gdy nagranie trafi na połączonego iPhone’a, otwórz tam notatkę i sprawdź tekst.

W przypadku nagrania w języku chińskim wybierz na iPhonie chiński jako język transkrypcji i w razie potrzeby pobierz Whisper. Możesz też użyć Apple Speech, jeśli urządzenie oferuje tę opcję dla chińskiego.

## Jak znaleźć słowo w nagraniu spotkania

1. Uzyskaj zgodę uczestników i zacznij nagrywać. Dodaj zakładkę, gdy padnie termin. Zatrzymaj nagranie i poczekaj na transkrypcję. Do mowy rosyjskiej wybierz GigaAM 4 i przetestuj jedno zdanie bez internetu.

2. Otwórz notatkę, stuknij lupę i wpisz część imienia. Przechodź między wynikami strzałkami. Stuknij zdanie, by usłyszeć, kto i na kiedy coś obiecał. Jeśli imię jest błędne, wyszukaj sąsiednie słowo.

3. Przed udostępnieniem pliku PDF lub Markdown popraw tekst. Podsumowanie i czat wymagają co najmniej 8 GB RAM i otwartej aplikacji. Sprawdź daty w nagraniu przed wysłaniem zadań do Przypomnień.

Sprawdź także sugerowane zadania i stuknij „To Reminders” pod listą. W razie potrzeby zezwól na dostęp i sprawdź terminy na domyślnej liście w aplikacji Przypomnienia.

Język interfejsu jest niezależny od języka rozpoznawania mowy.

![Dwa wyniki dla słowa „макеты” (makiety). Pierwszy prowadzi do 0:04 w przykładzie.](https://artemleonich.github.io/dictofon-support/assets/search-ru.png)

Przykład po rosyjsku · Wersja testowa · Symulator iPada · 3.3.0 (34) · RU · Dwa wyniki dla słowa „макеты” (makiety). Pierwszy prowadzi do 0:04 w przykładzie.

03:06 · GigaAM 4 · RU · Mac 1.2 (5)

## Spacer o 10:15 czy o 10:50?

Napisaliśmy fikcyjny wykład i wygenerowaliśmy 3 minuty i 6 sekund rosyjskiej mowy. Na Macu przetestowaliśmy kod transkrypcji, wyszukiwania i napisów z wersji testowej. Nie testowaliśmy mikrofonu iPhone’a.

Godzina 10:15 pada ponownie w 2:12. W 2:04 godzina 10:50 to przykład błędu. Wyszukaj «Орлов», by znaleźć odpowiedzialną osobę w 0:36 i 2:21. Z dwunastu planów dla dziesięciu osób zostają dwa.

> 01:35 · ~~на основание~~ → **на основании** одного наблюдения

W 1:35 system błędnie rozpoznał końcówkę rosyjskiego słowa. Sprawdziliśmy ją w scenariuszu i poprawiliśmy. Czas w tym pliku SRT podzielono równo między zdania, więc znaczniki są przybliżone.

[Scenariusz · TXT](https://artemleonich.github.io/dictofon-support/assets/lesson/reference-ru.txt)

[Surowy tekst · TXT](https://artemleonich.github.io/dictofon-support/assets/lesson/transcript-raw.txt)

[Jedna poprawka · TXT](https://artemleonich.github.io/dictofon-support/assets/lesson/corrected-once.txt)

[Przykładowe napisy · SRT](https://artemleonich.github.io/dictofon-support/assets/lesson/lecture.srt)

## Jak wyeksportować napisy SRT lub VTT

Poczekaj na zakończenie transkrypcji. Otwórz notatkę, stuknij „…” i wybierz eksport. Wybierz SRT lub VTT, potwierdź i zachowaj plik w aplikacji Pliki.

Porównaj pierwszy i ostatni napis z nagraniem. Gdy brakuje znaczników czasu dla wypowiedzi, Dictofon szacuje czasy na podstawie zdań. Popraw przesunięcia w edytorze napisów.

[Spacer o 10:15 czy o 10:50?](https://artemleonich.github.io/dictofon-support/pl/support.html#lecture)

macOS 26+

## Spotkania i uczestnicy

Na Macu otwórz spotkania i wyszukaj nagranie na liście. Sprawdź osobę i treść wypowiedzi. Aby przetwarzać lokalnie, pozostaw usługi zewnętrzne wyłączone.

W notatce na iPhonie stuknij Udostępnij i przed wysłaniem na Maca sprawdź, czy dołączony jest plik audio. W aplikacji Dictofon na Macu wybierz „Transcribe File…” i wskaż ten plik.

![Spotkania i uczestnicy · Dictofon](https://artemleonich.github.io/dictofon-support/assets/meetings-en.png)

Spotkania i uczestnicy · Wersja testowa · macOS · 1.2 (5) · EN

Wersja testowa · iOS 3.3.0 (35)

## Co się dzieje z mikrofonem podczas pauzy?

Stuknij ikonę klawiatury w prawym górnym rogu ekranu nagrywania. W razie potrzeby otworzy się konfiguracja. Podczas dyktowania stuknij pauzę na środku klawiatury. Po 45 sekundach ciszy dyktowanie wstrzyma się automatycznie.

W czasie takiej pauzy mikrofon może pozostać włączony do 10 minut. Nowa mowa nie jest zapisywana ani zamieniana na tekst. Przetwarzanie ostatniej frazy może się jeszcze zakończyć.

Stuknij trójkąt na klawiaturze, aby wznowić. Stuknij Stop, aby od razu wyłączyć mikrofon. Pauza w centrum sterowania również wyłącza mikrofon.

[Pauza z włączonym mikrofonem. Wznawianie na środku, Stop w prawym górnym rogu.](https://artemleonich.github.io/dictofon-support/pl/guides/offline-voice-keyboard-iphone.html#microphone)

## Pytania

### Jak zacząć dyktować?

W Ustawieniach → Ogólne → Klawiatura → Klawiatury dodaj Dictofon i zezwól na pełny dostęp. Uruchom sesję w Dictofonie i wybierz klawiaturę globusem w komunikatorze. Spróbuj w Notatkach, jeśli chronione pole lub aplikacja blokuje klawiatury zewnętrzne. Zatrzymaj sesję po dyktowaniu. W Dictofon 3.3.0 zezwól na dostęp do mikrofonu i aktywności na żywo. Przy wyłączonej blokadzie aplikacji dodaj Dictate Anywhere do centrum sterowania. Wybierz klawiaturę Dictofon w rozmowie, uruchom funkcję i zamknij centrum sterowania. Poczekaj na rozpoczęcie nasłuchiwania. Rób krótkie przerwy między zdaniami i na koniec stuknij Stop.

### Jakie pliki mogę otwierać?

Otwórz audio, wideo lub wiadomość Ogg/Opus zapisaną z Telegrama lub WhatsAppa. Eksportuj dźwięk, TXT, PDF, Markdown i napisy SRT lub VTT.

### Jak sprawdzić podsumowanie?

Zadaj pytanie o decyzję, przejdź z podsumowania do źródła i odsłuchaj fragment. Wyślij zadania do Przypomnień Apple.

### Jak opisać problem?

Podaj urządzenie, wersję systemu i aplikacji, kroki oraz wynik. Nie wysyłaj prywatnych nagrań, transkrypcji, haseł ani kodów.

## Napisz do nas

Podaj urządzenie, wersję systemu i aplikacji, kroki oraz wynik. Nie wysyłaj prywatnych nagrań, transkrypcji, haseł ani kodów.

[hoodoos-runaway5l@icloud.com ↗](mailto:hoodoos-runaway5l@icloud.com)

Deweloper · Artem Leonov · iOS 26+ · iPadOS 26+ · watchOS 26+ · macOS 26+ · App Store · iOS 3.2.1 · 2026-12-29 · Wersja testowa · iOS 3.3.0 (35) · Mac 1.2 (5)

[Otwórz w App Store](https://apps.apple.com/pl/app/id6755906319)
