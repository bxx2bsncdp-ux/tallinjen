# Tallinjen

Svenskt frågespel för 2–8 spelare där alla svar är tal mellan 0 och 1000. Spelas på en eller flera telefoner: https://bxx2bsncdp-ux.github.io/tallinjen/

## Lägg till frågor

Öppna `fragor.json` och lägg till en post. Spelet läser filen vid start, ingen kod behöver ändras.

```json
{
  "id": "sport-101",
  "question": "Hur många ...?",
  "answer": 42,
  "shortLabel": "Kort text på tallinjen",
  "category": "Sport",
  "difficulty": 2,
  "unit": "meter",
  "source": "https://sv.wikipedia.org/wiki/...",
  "sourceDate": "2026-12-24",
  "explanation": "",
  "check": ["ord nära talet i källan", ""]
}
```

- `id` måste vara unikt. Samma id ersätter en befintlig fråga.
- `answer` är ett heltal 0–1000. Avrundas svaret ska frågan innehålla "avrundat" eller "ungefär".
- `difficulty`: 1 lätt, 2 medel, 3 svår, 4 expert.
- En fråga som saknar något fält eller har fel svar hoppas över av spelet.

## Kontrollera frågor

Öppna `kontroll.html` på sidan. Den letar formfel och dubbletter och visar textstycket i källan där svaret står. Källorna är Wikipediaartiklar.
