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

## Filling it in

Everything you need to edit is marked with `<PLACEHOLDER>` text.

1. **CONFIG block** (top of `rechnung.tex`) — set once: your name, address,
   phone, email, `place` (for the date line), tax number (Steuernummer), and
   bank details (IBAN / BIC / bank).
2. **INVOICE block** (inside `\begin{document}`) — set per invoice:
   - `\InvoiceNumber`, `\InvoiceDate`, `\ServicePeriod` (Leistungszeitraum)
   - the recipient address in `\begin{letter}{...}`
   - the line items.

### Line items

Each item is one line. Quantity and unit price must be plain numbers (use a
`.` as decimal point in the source; output is formatted German-style with `,`):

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
- Build artifacts (including `rechnung.pdf`) are git-ignored — see
  `.gitignore`. Nothing personal is committed as long as the placeholders stay
  in place until you fill them in locally.
