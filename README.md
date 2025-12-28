# Kvíz

Cvičení na práci s DOM a podmínkami v JavaScriptu.

## Zadání

- Vytvořit repozitář ze šablony `cviceni-kviz`.
- Vybrat element s třídou `.question` a nastavit mu text kvízové otázky:
  - „Uveďte příjmení amerického vynálezce, který v roce 1876 jako první úspěšně podal patent na zařízení, které je dnes považováno za první telefon.“
- Pomocí `prompt()` získat odpověď od uživatele.
- Vybrat element s třídou `.answer__text` a vypsat do něj odpověď uživatele.
- Vybrat element s třídou `.answer` a:
  - pokud je odpověď `Bell`, přidat třídu `answer--correct`,
  - jinak přidat třídu `answer--wrong`.

## Použité metody

- `document.querySelector()`
- `prompt()`
- `element.textContent`
- `element.classList.add()`
- `if / else`
