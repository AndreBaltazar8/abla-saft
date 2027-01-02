# abla-saft

SAF-T (PT) 1.04_01 billing files for [Abla](https://github.com/AndreBaltazar8/ablac): a
typed model, a writer, a reader, checks, document signatures with their chain, ATCUD and
the QR code. Mozilla Public License 2.0.

**This isn't certified software and doesn't claim conformity with the Autoridade Tributária
e Aduaneira (AT).** Using it doesn't make a program certified: certification is AT's, for
a program, with a key declared to AT (Portaria 363/2010, articles 3 to 5). No file written
by this library has been through AT's validation. See [Not verified](#not-verified) and
[SOURCES.md](SOURCES.md), which says where each rule comes from and whether it was read.

## Start

With [Abla](https://abla.dev) installed, make a project and add the package:

```sh
ablac new my-app
cd my-app
ablac package add AndreBaltazar8/abla-saft
```

Replace `src/main.ab` with this program, which issues a signed invoice:

```abla
import github("AndreBaltazar8/abla-saft")
import "abla/fs"
import "abla/io"

fun main: int {
    val made = saftRsaSignerFromPem(path("key.pem").readText(), 1)
    val signer = made.signer
    if (signer == null) {
        eprintln(made.error)
        return 1
    }

    val address = SaftAddress("Rua das Flores, 12", "Coimbra", "3000-123", "PT")
    val header = SaftHeader("599999993", "599999993", "Exemplo, Lda.", address, 2026, "2026-01-01", "2026-12-31", "2026-03-31",
        "599999993", "Exemplo/Exemplo, Lda.", "1.0")
    val master = SaftMasterFiles(
        [SaftCustomer("C1", "500000000", "Cliente, S.A.", address)],
        array<SaftSupplier>(),
        [SaftProduct("S", "S1", "Consultoria", "S1")],
        [SaftTaxEntry("IVA", "PT", "NOR", "Taxa normal", percentage = dec("23"))])

    val lines = [SaftLine(1, "S1", "Consultoria", dec("2"), "H", dec("50.00"), "Consultoria em março",
        creditAmount = dec("100.00"), tax = SaftTax("IVA", "PT", "NOR", percentage = dec("23")), taxPointDate = "2026-03-14")]
    val number = "FT 2026/1"
    // "ABCD1234" stands for the validation code AT gives when the series is communicated.
    val invoice = SaftInvoice(number, saftAtcud("ABCD1234", number), SaftDocumentStatus("N", "2026-03-14T10:20:30", "ana"), "2026-03-14", "FT",
        "ana", "2026-03-14T10:20:30", "C1", lines, saftComputeTotals(lines))

    // Sets Hash and HashControl. "" for the first of a series; afterwards, the previous document's Hash.
    val signature = saftSignInvoice(invoice, signer, "")
    if (!signature.ok) {
        eprintln(signature.error)
        return 1
    }

    val file = SaftFile(header, master, salesInvoices = saftSalesInvoices([invoice]))
    val written = saftWrite(file)    // refuses a file with errors
    if (!written.succeeded) {
        for (issue in written.issues) eprintln("${issue.path}: ${issue.message}")
        return 1
    }
    val qr = saftQrForInvoice(file, invoice)
    if (!qr.ok) {
        eprintln(qr.error)
        return 1
    }
    if (!path("saft.xml").writeText(written.text) || !path("qr.png").writeText(saftQrImage(qr.message).png)) {
        eprintln("could not write saft.xml and qr.png")
        return 1
    }
    println(saftAtcudPrinted(invoice.atcud))
    0
}
```

Make a key to try it with, and run it:

```sh
openssl genrsa -out key.pem 1024
ablac run        # ATCUD:ABCD1234-1
```

It writes `saft.xml` and `qr.png`. [examples/invoice.ab](examples/invoice.ab) does the
same with the key and the folder as arguments.

## Money

`SaftDecimal` is an exact decimal of any size, and the library has no float type anywhere
(`make test` greps for one). `dec("12.50")` for values in code, `saftDecimalParse` for input,
then `plus`, `minus`, `times`, `dividedBy(other, places, mode)`, `rounded(places, mode)`,
`compare`, `text()`, and `money()` for exactly two decimals. Modes: `saftRoundHalfUp` (the
default), `saftRoundHalfEven`, `saftRoundDown`.

## The file

`SaftFile(header, masterFiles, salesInvoices, movementOfGoods, workingDocuments, payments)`.
Field names follow the XSD, with optional text as `""` and optional amounts as `null`.

| Table | Types | Control totals from |
|---|---|---|
| 1 Header | `SaftHeader`, `SaftAddress` | |
| 2.2 to 2.5 MasterFiles | `SaftCustomer`, `SaftSupplier`, `SaftProduct`, `SaftTaxEntry` | |
| 4.1 SalesInvoices | `SaftInvoice`, `SaftLine`, `SaftDocumentTotals` | `saftSalesInvoices(invoices)` |
| 4.2 MovementOfGoods | `SaftStockMovement` | `saftMovementOfGoods(movements)` |
| 4.3 WorkingDocuments | `SaftWorkDocument` | `saftWorkingDocuments(documents)` |
| 4.4 Payments | `SaftPayment`, `SaftPaymentLine` | `saftPayments(payments)` |

The XSD's other document types are allowed too; these were tried: FT, FS, FR, ND, NC; GR, GT,
GA, GC, GD; CM, CC, FC, FO, NE, OU, OR, PF, DC; RC, RG. Accounting tables 2.1 and 3 aren't
modelled. The reader names them in `skippedTables`, and the writer leaves them out.

`saftComputeTotals(lines)` gives a document's tax, net and gross, in euros.
`saftEurosFromForeign(amount, rate)` converts, and `SaftCurrency` records the original.

`saftWrite(file, options)` returns `succeeded`, `text`, `issues`, `errorMessage`, and writes
Windows-1252 by default, as AT's schema and demonstration file do. `saftCheck(file)` lists
`SaftIssue`s (`severity`, `code`, `path`, `message`) on its own. An `error` is what the XSD
rejects, including its assertions, keys and uniqueness, or a wrong control total; `saftWrite`
refuses those. A `warning` is what the Portaria asks and the XSD can't see.

`saftRead(bytes, maxBytes)` returns `file`, `issues` and `error`. A misnamed element, a bad
number or a missing field is an issue, not a silent loss. It refuses a DTD and reads no
external entity. Reading isn't checking: follow it with `saftCheck` and `saftVerifyChains`.

## Files too big for memory

`saftWrite` and `saftRead` hold the whole file. The streaming forms hold a document at a time.

### Writing

`saftStreamWriter(header, masterFiles, sink, options)` writes the header and master files at
once and each document as it is given, to an `XmlSink` from
[abla-xml](https://github.com/AndreBaltazar8/abla-xml) (`saftFileSink(path)` for a file). The
bytes are those of `saftWrite` for the same data.

SAF-T has its control totals before its documents, so they are given first, from SQL for
instance, and compared with the documents as they pass. A total that disagrees fails the write
at the end of its section.

```abla
val w = saftStreamWriter(header, masterFiles, saftFileSink(path("saft.xml")))
w.startSalesInvoices(numberOfEntries, totalDebit, totalCredit)   // SELECT count, sum, sum
while (true) {
    val page = nextPage()
    if (page.size == 0) break
    for (d in page) w.invoice(d)
}
w.endSection()
val r = w.finish()   // r.succeeded, r.errorMessage, r.issues, r.issuesDropped, r.documents, r.bytesWritten
if (!r.succeeded) path("saft.xml").remove()
```

- Sections are `startSalesInvoices`, `startMovementOfGoods(lines, quantity)`, `startWorkingDocuments`
  and `startPayments`, in that order, each with `endSection()`; documents go in with `invoice`,
  `movement`, `workDocument` and `payment`. `w.salesInvoices(entries, debit, credit, documents)`
  and its like take an iterator instead: `SaftInvoices`, `SaftMovements`, `SaftWorkDocuments`,
  `SaftReceipts`, each with `next()`, null at the end.
- `SaftTally` adds up a section the way the check does, if there is no SQL to ask: a caller making
  two passes over its documents gets the totals from the first.
- Every document goes through what `saftCheck` does to it. The first with an error stops the
  write, with nothing of it written. **The sink may by then have a part of the file, and so may
  a file sink's file: when `finish()` fails, the caller discards it.**
- `SaftWriteOptions(unchecked = true)` skips the check and the comparison, as for `saftWrite`.
- Signing is unchanged, and the caller's: sign a document, then give it to `invoice`.

### Reading

`saftStreamReader(source, options)` takes an `XmlSource` (`saftFileSource(path)` for a file).
`next()` says what came, and it is in the reader's fields until the next call:

```abla
val r = saftStreamReader(saftFileSource(path("saft.xml")), SaftStreamReadOptions(key = key))
while (true) {
    val kind = r.next()
    if (kind == saftReadEnd || kind == saftReadError) break
    if (kind == saftReadStart) use(r.header, r.masterFiles)
    if (kind == saftReadInvoice) store(r.invoice)     // and movement, workDocument, payment
    // saftReadSection, saftReadSectionEnd: r.section, r.entries, r.debit, r.credit, r.quantity
}
val report = r.report()  // succeeded, error, issues, errors, warnings, issuesDropped, chains, documents, skippedTables
```

It does what `saftRead`, `saftCheck` and `saftVerifyChains` do, on the golden and generated
files with the same issues and chain report. A section's totals are compared at its end, so a
wrong one is known only after its documents were given out. The differences a stream can't avoid:

- Header and MasterFiles must come before SourceDocuments, as the XSD says.
- Each series must be in sequence order. `saftVerifyChains` sorts first; here a number lower than
  the one before it is the problem `out_of_order`, and its signature won't verify.
- A second Header, MasterFiles or section is an issue, where `saftRead` reads only the first.

What is bounded, by `SaftStreamReadOptions`:

| Held | Limit | Default |
|---|---|---|
| The file | `maxBytes`, an error past it | 64 GiB |
| One document, or the header, while read | `maxDocumentBytes`, `maxDocumentNodes`, an error | 32 MiB, 1,048,576 |
| Master files, for the whole read | `maxMasterBytes`, `maxMasterNodes`, an error | 64 MiB, 2,097,152 |
| Issues and chain problems | `maxIssues` of each, the rest only counted | 1000 |
| One place per series | `maxSeries`, the problem `too_many_series` | 65,536 |
| Document numbers seen, as ranges in each series | `maxNumbers`, the error `too_many_numbers` | 1,048,576 |

Master files aren't streamed: documents are checked against them, so they are in memory for
both forms, and the memory of a stream grows with them. Numbers in sequence take one range however
many there are, so `maxNumbers` matters only for scattered ones; past it, repeats can't be
found, which is why it is an error. `saftStreamWriter` takes `maxIssues` and `maxNumbers` too.

## Signing

```abla
val made = saftRsaSignerFromPem(path("key.pem").readText(), version = 1)
val signer = made.signer ?? return         // made.error explains a bad key
val s = saftSignInvoice(invoice, signer, previousHash)
// s.ok, s.hash, s.hashControl, s.message, s.error
saftPrintedCharacters(invoice.hash)        // positions 1, 11, 21 and 31
saftProcessedByText(invoice.hash, 1234)    // "AxAx-Processado por programa certificado n.º 1234/AT"
```

- `previousHash` is the Hash of the last document of the same type and series, `""` for the first.
- `saftSignMovement` and `saftSignWorkDocument` are the same for tables 4.2 and 4.3. Receipts
  aren't signed. `saftSign(signer, date, entry, number, gross, previous)` signs bare fields.
- `SaftSigner` is an interface with `keyVersion()` and `sign(message)`, so a key can live
  in a device or service. `SaftRsaSigner` is the implementation here: RSA PKCS#1 v1.5 with
  SHA-1, as the Despacho requires, through ablac's `abla/crypto/rsa`: blinded, in constant-time
  arithmetic, checked before it returns. That isn't the same as protected: Despacho 3.1.4 requires the
  private key to be protected even while signing, and the signer holds its PEM as a string in memory, which
  nothing wipes. What ablac's module does and doesn't promise is in its
  `docs/stdlib/security-and-dates.md`. It needs randomness: on anything but x86-64 Linux, call
  `cryptoSetRandom` first, or signing fails. This needs an ablac with `abla/crypto/rsa`.
- Only 1024-bit keys are accepted: the Despacho fixes that size, and a larger signature
  wouldn't fit Hash's 172 characters.
- `saftVerifyChains(file, key)` walks every series. A changed field, a replaced Hash, a removed
  document and a Hash from another series are all caught. Without a key, only the sequence
  and the form can be checked. Removing the first documents of a file can't be seen from
  the file: those are counted in `unverifiable`, not passed as verified.
- `saftManualHashControl`, `saftDuplicateHashControl`, `saftIntegratedHashControl` give
  HashControl for recovered and integrated documents.

## ATCUD and QR code

- `saftAtcud(validationCode, documentNumber)` joins AT's code and the sequence number.
  Getting the code, by communicating the series to AT, is the program's job.
- `saftQrForInvoice`, `saftQrForMovement`, `saftQrForWorkDocument` and `saftQrForPayment`
  build the message from documents. `saftQrMessage(SaftQrData(...))` takes it field by field.
- `saftQrImage(message)` gives `png`, `svg` and `version` through
  [abla-qr](https://github.com/AndreBaltazar8/abla-qr): level M, byte mode, version 9 or more.
  The 30 x 30 mm minimum is the printed layout's to respect.

## The official XSD

`import github("AndreBaltazar8/abla-saft/xsd")` validates a file against the official schema with
[abla-xml](https://github.com/AndreBaltazar8/abla-xml)'s XML Schema 1.1 validator. The schema isn't
shipped (SOURCES.md): `make sources` fetches it, and the caller gives its bytes.

```abla
val xsd = saftXsdLoad(path(".sources/saftpt1.04_01.xsd").readText())   // schema, official, error
val schema = xsd.schema
if (schema != null && xsd.official) {
    val v = saftXsdValidateFile(schema, path("saft.xml"))   // streaming, any size
    for (e in v.errors) eprintln("${e.message} at ${e.path} (line ${e.elementLine})")
}
```

`official` says the bytes are those of `saftpt1.04_01.xsd` (`saftXsdSha256`). `saftXsdValidate(schema,
bytes)` takes a file in memory. `build/saft-xsd <xsd> <file>...` (`make programs`) prints each file's
first errors and `errors N`, and exits 1 when one is invalid. The schema adds nothing about control
totals or signatures: those are `saftCheck` and `saftVerifyChains`.

## Verified, with results

`make all`, run on 2026-10-31. CI runs the same checks on every push:

| Check | Result |
|---|---|
| Unit, golden and property tests (`make test`) | 7 programs, 137,303 checks, 0 failed (2026-10-31; the schema corpus below added an eighth) |
| The streaming writer against `saftWrite`, the 25 golden files and 200 generated ones | byte-identical |
| The streaming reader against `saftRead`, `saftCheck` and `saftVerifyChains`, on the same files and on broken and tampered ones, with an openssl-made key | the same issues and chain reports |
| 25 golden files and 200 generated ones through the **official XSD 1.1**, with abla-xml's validator (`build/saft-xsd`, 2026-11-02) | 225 valid, 0 errors |
| 130 files with one change each (`tests/xsd_test.ab`): wrong types, missing, extra and misordered elements, broken patterns, enumerations, bounds, assertions and keys, against the verdicts of [xmlschema](https://github.com/sissaschool/xmlschema) 4.1.0, an independent XSD 1.1 processor | the same verdict for all 130 (103 invalid), and xmlschema's first error at the same element and line for all the invalid ones but one: `xsi:type`, which this validator refuses as unsupported |
| The 279 golden, generated, invalid and AT demonstration files through both validators side by side (2026-11-02) | the same verdict and first error for every one |
| 26 deliberately invalid files through the official XSD, and `saftCheck` | all rejected by both (by xmlschema too) |
| Control totals of those files, recomputed in Abla (`build/check-files`, with its own fixed-point arithmetic, not `src/decimal.ab`) | 0 differences |
| 22 signatures with a throwaway key: messages rebuilt from the XML by `build/signed-messages`, `openssl dgst -sha1 -verify` | all verified, byte-identical to openssl's own, all rejected once tampered with |
| Chain breaks (changed amount, replaced Hash, removed document, wrong series, restarts) | caught, by unit tests with an openssl-made key |
| AT's 7 specification examples, message by message | identical, with the QR version of each figure |
| QR PNG through this repository's sibling reader and [zbar](https://github.com/mchehab/zbar) | read exactly |
| 119,991 decimal operations against GNU `bc` (`tools/check-decimals.sh`; against Python's `decimal` until it was replaced) | 0 differences |
| AT's own demonstration file through the official XSD, reader, check and writer | 0 XSD errors, 0 check errors, control totals agree, 3,726 elements rewritten with 0 differences; the streams give the same bytes and verdict |
| A file of 3,317,751,574 bytes (3.09 GiB, 540,000 documents), `make big`, local only and not in CI | written with a peak of 186 MB in 89 s; read with every check at 288 MB in 292 s; read and written again at 268 MB in 345 s, byte-identical.At 127 MB the same programs peak at 185 MB and 268 MB |
| That file's validity (2026-10-31) | `xmllint --stream` on a copy of the XSD reduced to 1.0: valid, the whole file. Control totals recomputed over the whole file (then in Python, now `build/check-big`): 0 differences. The official XSD through xmlschema: 0 errors, on a 1% sample. `make big` now validates the whole file against the official XSD with `build/saft-xsd` instead; not run at 3 GiB since |
| The official XSD 1.1 on a whole 1,107,940,980-byte file (180,000 documents) with `build/saft-xsd` (2026-11-02) | valid, in 75 s with a peak of 174 MiB |
| The same run with one wrong control total | refused at the end of its section |

**xmllint can't load the official schema.** It declares `vc:minVersion="1.1"` and has 19
`xs:assert` and an `xs:all` with repeating elements, which libxml2 doesn't support. Any other
program's "validated with xmllint" against this schema isn't possible without removing them.
[abla-xml](https://github.com/AndreBaltazar8/abla-xml)'s validator implements what the schema
uses, assertions included, and validates the official file untouched, streaming; see
[The official XSD](#the-official-xsd).

The schema and texts aren't in this repository: `make sources` downloads them and checks
their hashes. SOURCES.md says why.

## Not verified

- **AT's validation.** No file has gone through it. No public validator was found. Secondary
  sources describe AT's check as happening when a taxpayer uploads a file to e-Fatura, which
  wasn't tried.
- **Signatures against AT.** AT has no key of this library's users, and its demonstration
  file's key isn't published, so the Hash values of AT's file weren't verified. openssl is the
  reference used, following the commands in the Despacho.
- **No certificate.** `R:` and `SoftwareCertificateNumber` are 0 in every test file. A real
  program needs AT's number.
- Everything listed as unconfirmed below.

### Unconfirmed rules

Each of these was decided here for lack of a text that says so, and could be wrong:

1. **Rounding mode.** The Despacho says "rounded off to two decimals" (2.6.7) without a mode. Half up here.
2. **Where tax is rounded.** `saftComputeTotals` rounds per rate within a document, not per
   line. No text read prescribes either. A program can pass its own totals.
3. **QR field Q on a receipt.** Marked mandatory, but receipts have no signature to take it
   from. `saftQrForPayment` writes `Q:0`; that value isn't in any text read.
4. **Taxes in a receipt's QR.** `saftQrForPayment` puts the net total in L, from the table's
   note on receipts "without tax discrimination". A receipt that does discriminate (RC) should
   use `saftQrMessage`.
5. **Windows-1252 as a requirement.** The XSD and AT's demonstration file are in it, and the
   Portaria names no encoding. An AT FAQ (faqs-00276) reportedly says so, but only a search
   summary of it could be seen: the page returned 404 when fetched.
6. **Exchange rate direction.** The Portaria doesn't give it. Multiplying is what AT's
   demonstration file does (317.45 USD x 0.74075 = 235.15 EUR), an example rather than a rule.
7. **Bytes signed for a number that isn't ASCII.** No text read settles it, so signing refuses one.
8. **The QR on uncertified programs.** Portaria 195/2020, article 6, requires it from programs
   certified by AT. What R holds without a certificate isn't said; this writes 0.
9. **Whether anything changed since the texts.** The XSD is dated 2022-05-17 and the QR
   specification 2020. Later amendments weren't searched exhaustively. The ATCUD's start date
   was reportedly postponed by later Despachos, seen only in secondary sources.
10. **VAT rates and exemption codes.** The library takes them as data and asserts none as
    current law. The rates in tests are examples. M codes are checked by form only: their list
    is in the "Manual de Integração de Software", not read.
11. **Diário da República originals.** Its site served no text to the tools used, so the
    Portarias were read in AT's consolidated copies, and the Despacho only in AT's unofficial
    English translation. Declaração de Retificação 2-A/2017 wasn't read separately.

## Tests

`make test` is the unit, golden and property tests, and the schema corpus: it needs `make sources`
first, since the XSD isn't in this repository. The corpus (`tests/xsd/mutations.txt`) is one change
each to a valid file; `tests/xsd/expected.txt` is what xmlschema says of each, frozen data (xmlschema 4.1.0), recorded once
by a Python script that is no longer here (its provenance is in the file's header), and compared with on every run. `make big`
is local only. `make files`, `make signatures` and
`make at-demo` run the external checks above, taking their tools (openssl, zbar, bc) from Nix; `make check-codes` regenerates `src/codes.ab` from the XSD and compares it byte for byte. A signing test
makes its key with openssl when it runs and removes it: no private key is in this repository,
and the golden files' Hash values come from a fake signer that no RSA key could verify.

## License

[Mozilla Public License 2.0](LICENSE), like its dependencies
[abla-xml](https://github.com/AndreBaltazar8/abla-xml) and abla-qr. The big integer code is adapted from
[abla-pdf](https://github.com/AndreBaltazar8/abla-pdf).
