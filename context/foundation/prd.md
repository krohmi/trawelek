---
project: "Trawelek"
version: 1
status: draft
created: 2026-06-11
context_type: greenfield
product_type: web-app
target_scale:
  users: small
  qps: low
  data_volume: small
timeline_budget:
  mvp_weeks: 7
  hard_deadline: null
  after_hours_only: false
---

## Vision & Problem Statement

Osoba planujaca prywatny urlop do konkretnego kraju lub regionu musi dzisiaj recznie chodzic po wielu stronach, zeby zebrac informacje potrzebne do podrozy: typowe informacje turystyczne, pogode, atrakcje, komunikacje, koszty dojazdu, wypozyczalnie samochodow, ceny w restauracjach i sklepach, porady, najnowsze wpisy z mediow spolecznosciowych oraz informacje MSZ.

Wartosc produktu polega na agregacji tego, co moze byc przydatne lub potrzebne w jednej krotkiej podrozy, w jednym miejscu. Uzytkownik nie musi miec wczesniejszej wiedzy o miejscu; moze wiedziec duzo albo nic, a aplikacja ma zlozyc uzyteczny, sprofilowany pakiet informacji dla konkretnego miejsca, daty i typu podrozy.

## User & Persona

Primary persona: samodzielny turysta albo mala grupa/rodzina planujaca prywatny urlop.

Context: uzytkownik planuje krotki wyjazd, zwykle 7-14 dni, podajac kraj lub region, date oraz opcjonalnie typ podrozy, np. plazing, zwiedzanie albo trekking.

Moment: uzytkownik jest przed wyjazdem i chce w jednym miejscu zobaczyc komplet informacji potrzebnych do podjecia decyzji i przygotowania sie do podrozy.

Excluded persona: osoba zawodowo przygotowujaca plany podrozy dla innych, np. travel advisor.

## Success Criteria

### Primary

- Uzytkownik podaje miejsce, opcjonalna date i typ podrozy, a aplikacja generuje uzyteczny raport podrozny w jednym miejscu, ktory dotyczy dokladnie tych parametrow, ktore uzytkownik wybral, bez zmyslania.

### Secondary

- Raport mozna zapisac na koncie i pozniej do niego wrocic.

### Guardrails

- Aplikacja musi pokazywac dane dotyczace konkretnego kraju i/lub regionu; informacje nie moga mylic sie z innym krajem lub regionem.
- Kazde zrodlo musi byc podane; raport nie moze zawierac danych anonimowych ani wymyslonych.

## User Stories

### US-01: User generates a profiled travel report

- **Given** uzytkownik chce zaplanowac prywatny urlop do konkretnego kraju lub regionu
- **When** wybiera kraj lub region, opcjonalnie date oraz typ podrozy
- **Then** otrzymuje raport podrozny w jednym miejscu, sprofilowany pod wybrane parametry, bez zmyslonych lub anonimowych danych

#### Acceptance Criteria

- Raport dotyczy wybranego kraju lub regionu.
- Jesli uzytkownik podal date, raport uwzglednia ten kontekst czasowy.
- Raport jest sprofilowany pod wybrany typ podrozy.
- Raport pokazuje zrodla informacji.
- Raport nie zawiera danych bez zrodla.

## Functional Requirements

### Report generation

- FR-001: Uzytkownik moze wygenerowac raport bez logowania. Priority: must-have
  > Socratic: Uzytkownik potwierdzil, ze FR zostaje.
- FR-002: Uzytkownik moze wybrac kraj lub region z mapy albo listy. Priority: must-have
  > Socratic: Uzytkownik potwierdzil, ze FR zostaje.
- FR-003: Uzytkownik moze opcjonalnie podac date podrozy. Priority: must-have
  > Socratic: Uzytkownik akceptuje ryzyko opcjonalnej daty.
- FR-004: Uzytkownik moze wybrac typ podrozy, np. plazing, zwiedzanie albo trekking. Priority: must-have
  > Socratic: Uzytkownik akceptuje ryzyko profilowania pod typ podrozy.
- FR-005: Uzytkownik moze otrzymac raport podrozny sprofilowany pod wybrane miejsce, typ podrozy i opcjonalna date. Priority: must-have
  > Socratic: Uzytkownik potwierdzil, ze FR zostaje.
- FR-006: Uzytkownik moze zobaczyc zrodla informacji uzytych w raporcie. Priority: must-have
  > Socratic: Uzytkownik potwierdzil, ze FR zostaje.

### Account and saved reports

- FR-007: Uzytkownik moze zalogowac sie, zeby zapisac raport na koncie. Priority: must-have
  > Socratic: Uzytkownik potwierdzil, ze FR zostaje.
- FR-008: Zalogowany uzytkownik moze zapisac raport i wrocic do niego pozniej. Priority: must-have
  > Socratic: Uzytkownik potwierdzil, ze FR zostaje.

## Non-Functional Requirements

- Kazda informacja w raporcie ma wskazane zrodlo, a uzytkownik widzi kiedy dane zostaly pozyskane albo zaktualizowane.
- Raport nie pokazuje informacji bez zrodla i nie miesza danych pomiedzy krajami lub regionami.
- Uzytkownik widzi potwierdzenie rozpoczecia generowania raportu w czasie krotszym niz 2 sekundy.
- Uzytkownik widzi status lub postep podczas kazdego generowania raportu, ktore trwa dluzej niz 2 sekundy.
- Zapisane raporty i dane uzytkownika nie sa widoczne dla innych uzytkownikow.
- Aplikacja pozostaje uzyteczna na desktopie i telefonie w aktualnych glownych przegladarkach.

## Business Logic

Dla podanych przez uzytkownika parametrow aplikacja wybiera, porzadkuje, odrzuca i oznacza informacje wedlug wybranych kryteriow, aby przedstawic je w formie kompleksowej bez potrzeby szukania rozrzuconych informacji w innych miejscach.

Regula zuzywa parametry podane przez uzytkownika: kraj lub region, opcjonalna date oraz typ podrozy. Jej wynikiem jest raport, ktory pokazuje informacje przydatne dla wybranego wyjazdu i nie miesza ich z informacjami dotyczacymi innego miejsca.

Uzytkownik spotyka te regule w glownym flow produktu: po wybraniu parametrow dostaje raport, w ktorym informacje sa dobrane i uporzadkowane pod konkretny kontekst podrozy, a nie przedstawione jako anonimowy zbior linkow.

## Access Control

MVP pozwala wygenerowac raport bez logowania. Logowanie jest wymagane wtedy, gdy uzytkownik chce zapisac raporty na koncie i pozniej do nich wrocic.

Model dostepu jest plaski: kazdy zalogowany uzytkownik zarzadza swoimi planami podrozy. MVP nie rozroznia rol typu admin, member, guest ani wlasciciel planu / wspoluczestnik.

## Non-Goals

- Brak travel advisor workflow: MVP nie obsluguje profesjonalnego przygotowywania planow podrozy dla klientow.
- Brak wspoldzielenia i rol grupowych: MVP nie ma wlasciciela planu, wspoluczestnikow, zaproszen ani edycji przez grupe.
- Brak gwarancji pelnej kompletnosci internetu: raport agreguje uzyteczne zrodla, ale nie obiecuje znalezienia kazdej informacji dostepnej w sieci.
- Brak offline-first: aplikacja nie musi dzialac bez internetu.
- Brak natywnej aplikacji mobilnej: telefon jest obslugiwany przez aplikacje webowa w przegladarce.

## Open Questions

No open questions captured.
