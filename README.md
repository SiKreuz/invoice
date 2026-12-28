# Rechnung (German Kleinunternehmer invoice)

LaTeX invoice template for a German small business under **§ 19 UStG**
(Kleinunternehmerregelung — no VAT charged). Built on KOMA-Script `scrlttr2`
(DIN 5008 business letter) and compiles with **Tectonic**.

There is a matching receipt template in the
[`receipt`](https://github.com/SiKreuz/receipt) repo.

## Compile

```sh
tectonic invoice.tex
```

Produces `invoice.pdf`. Tectonic downloads any missing LaTeX packages on the
first run — all packages used here are in its standard bundle, so no manual
TeX Live installation is needed. Also works with `xelatex invoice.tex` or
`pdflatex invoice.tex`.

## Configuration

Your data lives in two files under `config/`, **not** in `invoice.tex`:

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
tectonic invoice.tex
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
All wording variants live in one "Phrasebook" block in `invoice.tex` (the
template at the repo root — not to be confused with `config/invoice.tex`, which
holds one invoice's data).

### Line items

In `config/invoice.tex`, each item is one `\LineItem` line inside `\Positionen`.
Quantity and unit price must be plain numbers (use a `.` as decimal point in the
source; output is formatted German-style with `,`):

```latex
\LineItem[06.07.2026]{Nachhilfe Mathematik (Einzelstunde)}{1}{25}
%         Datum       Beschreibung                        Menge Einzelpreis
```

The date (*Leistungsdatum*) is optional; without `[...]` the **Datum** cell stays
empty.

The position number (**Pos.**), the line total (`Menge × Einzelpreis`) and the
**Gesamtbetrag** are calculated automatically — you never number or add anything
up by hand. Add or remove `\LineItem`
rows as needed.

To change the intro line for a single invoice, add
`\renewcommand{\IntroText}{...}` to `config/invoice.tex`.

## German invoice requirements (§ 14 UStG)

Included by default:

- Sender name + address, recipient name + address
- Unique invoice number (Rechnungsnummer) and invoice date (Rechnungsdatum)
- Description, quantity and net price per item, and the total
- §19 note (replaces the VAT rate/amount):
  *„Gemäß § 19 UStG wird keine Umsatzsteuer berechnet."*
- **Steuernummer** in the letterhead and the letter foot (set `taxnumber` in
  `config/sender.tex`)

Up to you, per line item:

- **Leistungsdatum / Leistungszeitraum** (time of supply) — normally mandatory,
  even when it equals the invoice date. Shown in the **Datum** column, so fill in
  the date of every `\LineItem`.

> Not legal/tax advice — check your details against your own situation.

## Notes

- Numbers use the German format `1.234,50` via `siunitx`.
- All LaTeX commands and code comments are in English; only the text that
  appears on the invoice is German.
- Build artifacts (including `invoice.pdf`) and your `config/*.tex` files are
  git-ignored — see `.gitignore`. `invoice.tex` and the `*.example` files hold
  no personal data, so nothing private is committed.

## License

[MIT](LICENSE)
