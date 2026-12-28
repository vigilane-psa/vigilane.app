# vigilane.app

Strona aplikacji Vigilane (asystent kierowcy na Androida) na GitHub Pages, adres https://vigilane.app. Strona spółki: https://vigilane.pl.

- `index.html` – cała strona, po polsku i po angielsku w jednym pliku (przełącznik PL/EN; bez zapisanego wyboru język bierze się z przeglądarki).
- `prywatnosc/index.html` – polityka prywatności aplikacji (PL i EN; `?lang=en` otwiera wersję angielską). Ten sam adres jest w Konsoli Play i w ustawieniach aplikacji. Stoi na faktach z kodu: brak uprawnienia do internetu, brak zapisu położenia, nagrania 15 s + 10 s przez 30 dni i do 2 GB, skrót numeru VIN, dziennik jazd tylko w Vigilane Test. Zmiana któregoś = poprawka polityki i formularza „Bezpieczeństwo danych” w Konsoli Play.
- `fonts/` – Barlow i Barlow Semi Condensed (SIL Open Font License, `fonts/OFL.txt`), przycięte do znaków łacińskich.
- `img/` – ikona (`icon.svg`, `icon-32.png`, `icon-180.png`), obrazek do podglądu linków (`og.png`, 1200×630) i zdjęcie do ekranu jazdy (`droga.jpg`).
- Ekran jazdy na górze strony: zdjęcie z jazdy testowej z 25.11.2026 (powiększone, przycięte pod lusterkiem, tablice rejestracyjne zamazane), a na nim nakładka Vigilane narysowana w SVG w `index.html` – tor jazdy, ramka auta z odległością, linie horyzontu i deski oraz pasek u góry, w miejscach i z wartościami z dziennika tej jazdy (58 km/h, auto 9,4 m przed Tobą, ZA BLISKO). Mapa z nawigacją to rysunek SVG.
- Teksty o działaniu aplikacji pochodzą z jej instrukcji (`app/src/main/res/values*/strings.xml` w repozytorium Vigilane) – przy zmianie aplikacji warto sprawdzić, czy strona dalej się zgadza.

© VIGILANE P.S.A.
