# Rechnung (German Kleinunternehmer invoice)

LaTeX invoice template for a German small business under **§ 19 UStG**
(Kleinunternehmerregelung — no VAT charged). Built on KOMA-Script `scrlttr2`
(DIN 5008 business letter) and compiles with **Tectonic**.

## Compile

```sh
tectonic rechnung.tex
```

Produces `rechnung.pdf`. Tectonic downloads any missing LaTeX packages on the
first run — all packages used here are in its standard bundle, so no manual
TeX Live installation is needed. Also works with `xelatex rechnung.tex` or
`pdflatex rechnung.tex`.

## Configuration

Your data lives in two files under `config/`, **not** in `rechnung.tex`:

| File | What | Git |
|---|---|---|
| `config/sender.tex` | Your static data (name, address, phone, email, bank) | ignored |
| `config/invoice.tex` | One invoice (recipient, items, number/date, options) | ignored |

Both are gitignored, so nothing private is committed. Committed
`*.tex.example` templates sit next to them — if a real file is missing, the
build falls back to the example, so a fresh clone still compiles.

**First-time setup:**

```sh
cp config/sender.tex.example  config/sender.tex     # fill in once
cp config/invoice.tex.example config/invoice.tex    # edit per invoice
tectonic rechnung.tex
```

Everything to fill in is marked with `<PLACEHOLDER>` text. For each new invoice
you just edit `config/invoice.tex` again; the generated PDFs are your archive.

### Options (per invoice)

Two switches in `config/invoice.tex` change the German wording automatically:

- `\def\Anrede{Sie}` or `{Du}` — formal vs. informal address (pronouns in the
  body text and the closing).
- `\def\Rechnungsart{Dienstleistung}` or `{Artikel}` — services vs. goods
  (intro line and the private-sale / services tax note).

`\Greeting` is set by hand (it's name/gender specific), e.g.
`Sehr geehrte Damen und Herren`, `Sehr geehrter Herr Müller`, or `Hallo Max`.
All wording variants live in one "Phrasebook" block in `rechnung.tex`.

### Line items

In `config/invoice.tex`, each item is one `\LineItem` line inside `\Positionen`.
Quantity and unit price must be plain numbers (use a `.` as decimal point in the
source; output is formatted German-style with `,`):

```latex
\LineItem{1}{Nachhilfe Mathematik (Einzelstunde)}{8}{25}
%         Pos. Beschreibung                        Menge  Einzelpreis
```

The line total (`Menge × Einzelpreis`) and the **Gesamtbetrag** are calculated
automatically — you never add anything up by hand. Add or remove `\LineItem`
rows as needed.

## German invoice requirements (§ 14 UStG)

Included by default:

- Sender name + address, recipient name + address
- Unique invoice number (Rechnungsnummer) and invoice date (Rechnungsdatum)
- Description, quantity and net price per item, and the total
- §19 note (replaces the VAT rate/amount):
  *„Gemäß § 19 UStG wird keine Umsatzsteuer berechnet."*

Currently **not shown** (removed on request) — note these are normally still
mandatory under § 14 UStG, so re-add them if they apply to you:

- **Steuernummer / USt-IdNr** — required on invoices over 250 € gross. Re-enable
  the commented-out "Steuer" block in `\setkomavar{firstfoot}{…}`.
- **Leistungsdatum / Leistungszeitraum** (time of supply) — required even when it
  equals the invoice date. Re-add a line in the info block or the body, e.g.
  *„Leistungsdatum entspricht Rechnungsdatum."*

> Not legal/tax advice — check your details against your own situation.

## Notes

- Numbers use the German format `1.234,50` via `siunitx`.
- All LaTeX commands and code comments are in English; only the text that
  appears on the invoice is German.
- Build artifacts (including `rechnung.pdf`) and your `config/*.tex` files are
  git-ignored — see `.gitignore`. `rechnung.tex` and the `*.example` files hold
  no personal data, so nothing private is committed.
