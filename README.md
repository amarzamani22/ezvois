# EZvois — Notes in. Invoice out.

A one-page invoice and quotation maker. Type short job notes in Malay, English or short forms and EZvois turns them into proper line items with English and Bahasa Malaysia descriptions, then downloads a clean A4 PDF.

It is a plain website: no server, no database, no AI account needed. It runs fully on GitHub Pages.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app |
| `ezvois-nav.png` | Logo in the top bar |
| `ezvois-icon.png` | Browser tab icon |

## Put it on GitHub Pages

1. Sign in to GitHub and click **New repository**. Name it, for example `ezvois`.
2. Click **uploading an existing file**, drag in the three files above, and click **Commit changes**.
3. Open **Settings → Pages**. Under **Branch**, choose `main` and `/ (root)`, then click **Save**.
4. Wait a minute or two. Your site will be at `https://YOUR-USERNAME.github.io/ezvois/`.

**Privacy:** the repository and site are public, so the business address and bank details are **not** in `index.html`. The first time you open the site, fill them in under **1. Your business**. They are saved only in your own browser (back them up with **Back up my data**).

## Writing notes

One job per line: quantity, what was done, price.

```
3 set lampu kalimantang led berkembar rm95
1 point wiring aircond kabel 2.5mm 240
2 pt plug 13a @45
pasang aircond 1.5hp 1 unit 250
15 kaki paip copper rm18
```

- Price: `rm95`, `@95`, or just the last number on the line (this is the **unit** price).
- Quantity and unit at the start: `3 set`, `2 pt`, `15 kaki`, `10m`.
- Sizes like `2.5mm`, `13a`, `1.5hp` are kept in the description.
- If a job isn't recognised, it is marked **check wording**. Write the English yourself once. When you download the PDF, EZvois remembers it, and it shows up under **Your saved items** next time.

## Changing things

Open `index.html` in any text editor (on GitHub: click the file, then the pencil icon).

- **Business details:** the `DEF` block near the top of the `<script>`.
- **Job phrases:** the `T` list just below it. Each entry has keyword groups (`k`), a title (`t`), English (`en`), BM (`ms`) and a default unit (`u`). Add your own jobs at the top of the list.
- **Short forms:** the `SHORT` list (for example `lmpu: 'lampu'`).

## Your data

Invoices, saved items and any changes to your details are stored **in your browser only**. They don't sync between your phone and laptop. Use **Back up my data** now and then. On a new device, open the site and use **Restore backup**.

The PDF needs an internet connection the first time, to load the PDF library from cdnjs.
