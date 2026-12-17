# Kako Pandocom pretvoriti Markdown datoteku u HTML

## Cilj

Cilj je pretvoriti Markdown datoteku u HTML datoteku format pomoću alata Pandoc.

## Preduvjeti

- Instaliran Pandoc.
- Postojeća Markdown datoteka (.md).
- Terminal ili naredbeni redak.

## Koraci

1. Otvorite terminal.
2. Prijeđite u mapu u kojoj se nalazi Markdown datoteka.
3. Provjerite je li Pandoc instaliran naredbom:

   ```bash
   pandoc --version
   ```

4. Pokrenite naredbu za pretvorbu:

   ```bash
   pandoc dokument.md -o dokument.html
   ```

5. Pričekajte završetak pretvorbe.
6. Provjerite je li HTML datoteka uspješno izrađena.

## Očekivani rezultat

Dobivena je HTML datoteka koja sadrži sadržaj izvorne Markdown datoteke.
