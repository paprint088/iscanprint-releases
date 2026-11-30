# iScan&Print (C# / WinForms, .NET 8)

Owner and developer: **XIS Systems** · ©2026-2027 XIS Systems · Version 1.0.0 (set by `<Version>` in `IdCopyStation.csproj`).

**iScan&Print gets the most out of the scanner and printer you already have – a multifunction printer or two
separate machines – so every ID, booklet and document comes out right the first time, on the least paper, at the
right price.** It turns a Windows PC, any WIA scanner and any Windows printer into a guided copy counter: it finds,
straightens, crops and lays out each original on the right paper, prints customers' files from their phones as if
they were scanned, and prices every page by the ink it actually uses.

**Copy mode** scans the original on the flatbed (or through the document feeder). **Print mode** prints customers'
photos, PDFs and Word files as clean, flat, upright pages. Output is printed (**Copy** / **Print**) or saved
(**Save to File**, PDF or JPG).

## About iScan&Print

### What it does that other scan and print software usually doesn't
| Feature | What it means at the counter |
|---|---|
| **ID cards, front and back on one sheet – automatically** | The card is found on the glass, straightened, cropped and printed at true size; front above back, 40 mm apart, centred. No measuring, no second sheet. |
| **Booklets and passports as spreads** | Open spreads are cropped from the glass; with **2in1** two spreads share one sheet (upper and lower half). |
| **Extract From Copy** | Takes the passport or ID image out of an old photocopy and prints it clean in the centre of a new sheet – a service most shops can't offer. |
| **Phone photos printed like scans** | Photos of pages are straightened, flattened and cleaned; PDFs and Word files are printed too. Files arrive by drag & drop or Bluetooth; perspective crop fixes the rest. |
| **Price by ink coverage** | Every page is measured and priced from the shop's pricing matrix – a page of text costs less than a full-colour photo page; **blank pages are skipped and free**. |
| **A real order list** | Each job is a priced line; **Settle Payment** saves the transaction (opens in Excel). **Hold list** serves the next customer while one waits; **Payment first** prints only after paying. |
| **Shows where to place the original** | An animation on a drawing of the scanner glass shows the exact position for each option, and where the copy will print. |
| **Paper and ink savers** | **2in1** (two pages per sheet), blank-page skipping, **Density** (lighter or darker), B&W with one click. |
| **Phone remote** | Run the counter from a phone on the shop's Wi-Fi – options, copies, Copy / Print, the order list and the printer. |
| **One account, many PCs** | Prices and interface colours follow the account to every PC it signs in to. |
| **Made for busy hours** | F1–F7 shortcuts, Enter to copy, reprint within 5 minutes without rescanning, a first-time guide for new staff. |
| **Private by design** | Customers' IDs and documents stay on the PC; nothing is uploaded. |

### Compared with a multifunction printer's own copy buttons
| | Copy button on an all-in-one | iScan&Print |
|---|---|---|
| ID card front + back | Some models have an ID-copy button: it copies the glass area as placed – crooked if the card is crooked | Each side found, straightened and cropped; true size; placed together on one sheet |
| Passports, bank books | Copies the whole glass, edges and shadows included | Spreads cropped and laid out, two per sheet with 2in1 |
| Blank pages | Printed (and paid for) | Skipped, never charged |
| Customers' phone files | Needs the maker's phone app, a USB stick or e-mail | Drag & drop or Bluetooth; straightened like a scan |
| Charging customers | Page counter only | Each page priced by ink coverage; order list, Settle Payment, transactions |
| Hardware | Scanner and printer fixed together | Any scanner with any printer – including the all-in-one's own scanner and printer |
| Guidance | Small control panel | Large screen, placement animation, first-time guide, phone remote |

iScan&Print doesn't replace the all-in-one: it can drive the all-in-one's own scanner and printer, and simply adds
what the panel can't do.

### Who benefits
- **Personal users** – neat, true-size copies of IDs and passports for applications, school and office documents
  printed straight from a phone, PDFs instead of piles of paper, and 2in1 and blank-page skipping to make ink and paper
  last longer.
- **Print and copy shops – more sales from the same machines:** faster service per customer (pick the option, place
  the original where the screen shows, press Copy) means more customers served per hour; pricing by ink coverage stops
  undercharging for heavy colour pages; extras (600 dpi, 120 %, filters) are charged every time; nothing is forgotten
  because every job lands on the order list; **Payment first** ends unpaid prints; **Hold list** lets one staff member
  serve several customers at once; reprints are charged in two clicks; and new services – clean copies from old
  photocopies, two IDs or spreads per sheet – bring in new customers.
- **Corporate offices – lower printing costs:** fewer sheets (2in1, blank pages skipped), less ink (Density Lighter,
  B&W in one click), output from low cost-per-page printers instead of copier click charges, every job recorded with its cost
  in the transactions file (hold a list per department or project to see who uses what), and no customer or employee
  documents leaving the PC.

### Function-specific hardware instead of one all-in-one (offices)
- **Best device for each job** – a fast duplex document scanner and a high-volume, low cost-per-page printer, each
  chosen for its own work instead of a compromise bundled in one box.
- **No single point of failure** – a paper jam or empty toner doesn't stop scanning, and a scanner fault doesn't stop
  printing.
- **Replace or upgrade one part at a time** – add a faster printer next year without throwing away a good scanner.
- **Lower entry and running costs** – two mainstream devices often cost less to buy than one office multifunction
  machine, avoid lease and per-click contracts, and can use widely available consumables.
- **Put each device where it's needed** – the scanner at reception or HR, the printer where the volume is; iScan&Print
  uses whichever ones the PC can reach.
- **Honest trade-offs** – it needs a Windows PC running the app, and two devices take more desk space. Very high
  volumes with stapling or booklet finishing still call for a production copier.

## Build & run
1. Install the **.NET 8 SDK** (Windows 10/11, x64).
2. In this folder run:
   ```
   dotnet restore
   dotnet run -c Release
   ```
   A Release build needs the licence settings filled in (see *Account & licence*); for development
   without a licence server use `dotnet run` (Debug), which runs unlocked.
   **Standalone EXE** (runs on a PC without .NET): double-click `publish.cmd`, or run
   `dotnet restore -r win-x64` then `dotnet publish -c Release -p:PublishProfile=Standalone`.
   **Installer:** when Inno Setup 6 is installed (free: `winget install JRSoftware.InnoSetup`), `publish.cmd` also builds
   `publish\iScanPrint-Setup.exe` from `installer\iScanPrint.iss`, with the version from `<Version>`. It installs for the
   current Windows user only – **no administrator rights** – to `%LocalAppData%\Programs\iScanPrint`, adds a Start menu
   shortcut and (optional) desktop shortcut, shows a short terms summary (`installer\terms.txt`), closes a running
   iScan&Print before replacing it, and appears in *Settings → Apps → Installed apps* with an uninstaller that asks
   whether to also delete the settings and sales records in `%AppData%\IdCopyStation` (default: keep). The install folder
   is writable, so the app's own updater keeps working; at start-up the app writes its version into the Installed apps
   entry (`InstallInfo.cs`) so it stays right after self-updates. Keep the `AppId` in the .iss unchanged forever.
   Code signing: set `SIGNTOOL_CMD` (see the comment in the .iss) and `publish.cmd` signs the installer.

   The result is `publish\iScanPrint.exe` – the only file needed to run it (no `.pdb` debug file and no `pricing-engine` folder: the ink-coverage engine and its default matrix are inside the EXE; `publish.cmd` removes those left by earlier publishes). Every publish names the program **iScanPrint.exe**; project folders, the source and the `%AppData%\IdCopyStation` data folders keep their names, so saved prices and transactions carry over. (`dotnet run` during development still runs as IdCopyStation.) The first publish needs internet
   to download the .NET runtime packs; **NU1100** means NuGet could not download them – check the connection,
   run `dotnet nuget locals all --clear`, and try again (the project's `NuGet.Config` points NuGet at nuget.org).
3. NuGet packages: OpenCvSharp4 (+ runtime.win, Extensions) for image processing, PDFsharp for PDF output.
   Scanning uses Windows WIA; uploaded PDFs use the Windows PDF engine; text orientation uses Windows OCR.

## Main window
The main window is laid out like a shop counter till: **the job on the left, the customer's order list on the right.**
It is designed for about **1250 px** wide (the minimum, or the screen width if smaller) and opens at 1280×820; below
about **760 px** tall the job side scrolls instead of squashing.

| Area | What's there |
|---|---|
| **Top of the window** | No bar: the job starts right under the window's title bar (which shows the app name and logo). |
| **Mode / colour** | **Copy \| Print** – Copy scans originals, Print uses files – and the **Color \| B&W** button: both words shown, the active one highlighted; a click flips it (B&W = every output sheet, printed or saved, in black & white). |
| **Scanner / Printer** (top right) | The scanner and printer in use, each followed by **▾**: click to choose another. At start-up the **first installed scanner** and Windows' **default printer** are selected. |
| **Option tiles** | Four tiles, each with a second line and its key: **Documents** *(Letters, forms – any pages)* **F1**, **Booklets** *(Passport, bank book)* **F2**, **ID Cards** *(Licence, UMID, school ID)* **F3**, **Extract From Copy** *(Crop part of a page)* **F4** (Copy mode only). |
| **Options row** | Icon buttons under the tiles – pressed (filled) = on, released = off, greyed = not available for the chosen option: **Paper Size** (Documents – click for the list), **2in1** (**F5**), **120%** (Enlarge, **F6**), **Collate** (pressed automatically when copies > 1, greyed at 1 copy), **Preview** (Preview before output, **F7**) and **Density** (click: Normal → Darker → Lighter; filled when not Normal). |
| **2in1** | **ID Cards / Booklets**: on = **back to back** (front and back – or cover and inside page – on one sheet), off = **one side** (ID Cards) or **page by page** (Booklets: scan one page and stop, or keep scanning more; each page on its own sheet). **Documents**: on = **2 pages per sheet** (side by side at half size; page 1 on the top half when the sheet is held upright), off = one page per sheet. Not used by Extract From Copy. |
| **Density** | Darker deepens grey text and light colours; Lighter does the opposite; white paper stays white and black stays black. Applies to every printed or saved sheet. |
| **Scan settings** | One summary line, e.g. *Scan: A4 (210 x 297 mm) · 300 dpi ▾* – click to open or close it. It opens automatically for **Documents** and **Extract From Copy** in Copy mode. Inside: the scan size list (**A6** picked and locked for ID Cards, **A5** for Booklets; Letter, A4, and – only with ADF – Long and Legal for Documents and Extract), **ADF** (shown only if the scanner has a feeder) and the **300 \| 600 dpi** button (both shown, active highlighted; click to flip). Not used in Print mode. |
| **Placement animation** | In **Copy** mode for **Documents**, **Booklets** and **ID Cards**, the big area shows how to place and scan the original on the scanner glass (rulers mark A6 / A5 / A4 from the top-right corner: an ID card goes in the A6 area, a booklet lies open and turned 90° in the A5 area – its copy is turned too, except in 2in1 where the two spreads keep their orientation – and a document covers the glass) – front only, or front, flip, back for 2in1; a booklet is shown open, and
for 2in1 its page is turned so the second scan is the next spread – with the instruction (e.g. *Place original to the A6 position of flatbed*) as its caption, plus where the copy will print (Booklets / ID Cards: *It will be printed at the center of the page.*, or with 2in1 the upper / lower part). The document sample is in colour; with **B&W** the copies on the page are drawn in grey. With **ADF** ticked (Documents), the scanner is shown with its lid closed and the colour pages are pulled one by one into the document feeder past the red read line. |
| **Files** | In **Print** mode and for **Extract From Copy**: the instruction line, **File Upload…** / **Clear**, **Bluetooth**, or **drag & drop** images, PDFs, Word files or a folder onto the panel (it lights up). |
| **Action column** | **Copies** and **− [copies] +** (type the number, click − / +, or press **+ / −**; 1–99); a one-line summary of what will happen (e.g. *2 copies · Color · A4 · 2 pages per sheet · EPSON L3210*); the big **Copy** / **Print** button (**Enter**); under it, why it is greyed or what to fix first (e.g. *Add files first…*, *No scanner found. Check the USB cable and that the scanner is switched on.*) and the last job error in red; **Save to File**. |
| **Order list** (right) | A side panel. Slim while charging is off and empty; tick **Charge jobs to this order list** and it widens: each job is a line with its **pages** (scanned, or inside the files) and its **amount** – as an estimate before it runs, then final – plus the **Total**, **Settle Payment**, **New order list** and the **Transactions file** link. Under the tick: **Payment first** and **Hold list · Held lists (n) ▾** (see *Order list & pricing*). |
| **Recent jobs** (under the order list) | The last three printed jobs with time left, a copies box and **Reprint**; the **Recent jobs** heading opens the full list. |
| **Status bar** (bottom) | Left: the latest message (*Ready.*, job results, errors). Right: **📱 Phone remote** with a dot (grey = on, no phone yet; green = a phone is connected), **⚙ Settings ▾** (opens upwards: Pricing matrix…, Interface color…, **Help & support…** – the website's Support page with the FAQ and the support assistant) and the **ⓘ** icon (About iScan&Print; its name shows on hover). |

**Keyboard:** F1–F4 option tiles · F5 2in1 · F6 120% · F7 Preview · Enter Copy / Print · + / − copies.

**First-time guide:** notes that point at the main controls, one part at a time – *Getting started* when the app first
opens (mode, colour, scanner / printer, tiles, options, copies, the big button, Save to File, Settings, charging), then a
part for each option the first time it is used in Copy mode (Documents, Booklets, ID Cards, Extract From Copy), one for
Print mode, and a separate *Order List* part the first time **Charge jobs** is ticked. Each note has **Back**, **Next**
(**Done** on the last) and **Got it**, which closes the whole guide; Esc closes the current part. **Settings → Show the
guide** starts it again from the beginning. What has been shown is kept in `%AppData%\IdCopyStation\preferences.json`.

**Perspective crop:** with **Preview** on, the preview for **Documents** and **Extract From Copy** (Copy mode) has a
**Perspective crop…** button: drag the four corners onto the page and it is straightened as if scanned from above
(Auto-detect and Whole image are there too). Uploaded files are cropped in the Files page viewer, as before.

Buttons, option tiles, the Copy | Print and Color / B&W switches, the Files panel and text / number boxes have
rounded corners (drawn smoothly, in every window except the Account / sign-in window). Drop-down lists (Scan area size, Paper) are drawn by
Windows itself and keep square corners.

## Interface color
**Interface color** (⚙ Settings, bottom right) chooses the colours of every window – the main window, all dialogs and the title bars:
- **Default** – light, the program's own colours (the logo's cyan, magenta, yellow and black on white and soft grey).
- **Dark** – dark panels and a dark title bar, easier on the eyes in a dim shop or at night.
- **Custom** – your own five colours: **Background**, **Panel**, **Text**, **Accent** (Copy / Print buttons, selected option) and **Button** (Settle Payment, selected mode). Pick each with **Choose…**, by clicking its swatch, or by typing a hex code like `#0072A8`. Everything else (secondary text, borders, highlights, button text) is worked out from those five so it stays readable; a warning appears if the text colour would be hard to read. **Start again from the Default colours** resets the five.

Changes show at once in every open window. The **Account** (sign-in) window is the exception: it always keeps the
standard Windows look – standard colours and square corners – whatever is chosen here. **Save** keeps the choice in `%AppData%\IdCopyStation\theme.json`;
**Cancel** puts the previous colours back.

| | Background | Panel | Text | Accent | Button |
|---|---|---|---|---|---|
| **Default** | `#EEF0EE` | `#FFFFFF` | `#16181A` | `#0072A8` | `#16181A` |
| **Dark** | `#121416` | `#1E2226` | `#ECEEEF` | `#3CC2EE` | `#ECEEEF` |

## Logo
The **Process stack** logo – four sheets fanned out in cyan `#00A3D9`, magenta `#C8177E`, yellow `#F5C400` and
black, the front one being the finished copy – is the program icon (`Assets\app.ico`: 16 to 256 px, with simplified
small sizes so it stays clear in the taskbar), appears in every window's title bar (drawn as vectors,
sharp at any screen scaling, brighter colours in Dark), and is the phone remote's home-screen icon.
`Assets\logo.svg` and `Assets\logo-1024.png` are the master files for the website, signs and print.

## Copy mode options
| Option | Behaviour |
|---|---|
| One Side (ID Cards / Booklets) | One scan, centred on A4. Large booklets (passport, seaman's book…) are **not rotated**; if too big they are shrunk to fit. |
| Back to Back | Two scans. **IDs**: front above back, centred, 40 mm gap. **Booklets**: cover in the upper half, inside page in the lower half; small booklets (e.g. yellow card) turned 90° if that fits better. |
| Extract from Copy | Scans the whole page (Letter or A4), or uses the first uploaded file, crops the booklet image off the copy and centres it on A4. **Save to File is disabled**. |
| Multiple Pages (Booklets) | Page by page, size locked to **A5**, Enlarge greyed out. Each page turned upright (portrait) and centred on A4. **Copy** prints after every scan; **Save to File** saves all pages at the end. |
| Documents | Full-page copies of loose pages, each fitted to the selected **Paper Size**. **Flatbed**: full-page size (Letter or A4), one page per scan, Yes = next page / No = finish. **ADF** (if ticked): every page in the feeder is scanned at the Scan Setting size – Letter, A4, Long or Legal. **Copy** prints all pages as one job with copies/collate; **Save to File** saves them as PDF or JPG. |

## Print mode
Upload one or more photos, images, PDFs or **Word documents (.doc, .docx)** – every PDF / Word page counts as one image. Word files are converted to PDF once (with Microsoft Word if installed, otherwise LibreOffice) and then previewed, printed, saved and priced exactly like a PDF; the converted copy is cached in `%LocalAppData%\IdCopyStation\converted` until the document changes.

| Option | Behaviour |
|---|---|
| **Documents** | Each image is one document page, fitted (enlarged or reduced) to the selected **Paper Size**. |
| **ID Cards – One Side** | Each image is one ID card, printed at ID card size (85.6 mm long side) in the centre of A4. Enlarge to 120% is available (off by default). |
| **Multiple Pages** | Each image is one booklet page (passport, seaman's book, yellow card…): page edges found, perspective corrected, text turned upright, then centred on its own A4 sheet. A photo has no real size, so the page is made as large as the Copy – Booklet A5 scan area (148×210 mm portrait, 210×148 mm for an opened spread). Enlarge is off. |
| **ID Cards – Back to Back** | Images are taken in pairs – front, back, front, back… Front above back, centred on A4 with a 40 mm gap. An unpaired last image is printed alone. Enlarge to 120% is available. |
| **Booklets – One Side / Back to Back** | Booklet photos (booklet page detection). One Side: centred on A4. Back to Back: images in pairs – cover, inside… – cover in the upper half, inside page in the lower half, turned to fit. Sized like an A5 booklet scan. |

Processing for every image:
1. **Edge & corner detection** – finds the page/card outline to separate it from the table or floor (strong edges first, then faint ones for a white page on a light desk). Only realistic outlines are accepted (corners 60–120°, opposite sides of similar length) and the **largest** one is used; for ID cards the outline must also have card proportions, long side 1.42–1.76 × short side (so a QR code, photo or printed box on the card, or the pop-up window around a digital ID in a phone screenshot, is never taken for the card). Outlines seen straight on (screenshots, scans) are cropped to their exact rectangle, so rounded card corners don't skew the crop. Soft outlines are searched again at a smaller size. For **booklets** the "paper" area (light, low colour) is also used, so an opened passport is found as a whole spread even when its two pages differ in colour or run off the photo. On a plain or white background (faint page edges), everything that differs from the background colour around the photo's edge is taken as the booklet. If the photo is **already cropped to the page** (paper all around the edge), the geometry is left untouched.
2. **Perspective correction** – warps it to look scanned flat from directly overhead (A4/Letter or ID-card proportions are snapped when close).
3. **Clean-up filter** – *Magic Color*, *No Shadow*, *B&W Document* or *Original* (choose *Original* or *No Shadow* if a card photo looks too harsh).
4. **Upright text** – Windows OCR tries 0/90/180/270° and keeps the rotation with the most real words (only sideways pages are fixed if no OCR language is installed).
5. **Filter & Crop** – chosen per page in the **Files** page viewer (click the file name, then click a page):
   - **Filter** – Original (default), Magic Color, No Shadow or B&W Document, each with sliders: *Shadows* (0–100 % shadow removal), *Brightness*, *Contrast*, *Saturation*, *Sharpness* (Magic Color / Original), *Threshold* (B&W – more or less ink). **Reset adjustments** returns to the filter's standard look; **Use this filter on all pages** copies it to every page of the file.
   - **Perspective crop…** – drag the four corners onto the page or card; the area is straightened as if scanned from above. **Auto-detect page** / **Use whole image**.
   - **Resize – 100% +** – click **-** or **+** to change the page's size on the sheet in 10% steps (10–300%, 100% = normal placement). The page grows or shrinks around the centre of its place; anything beyond the paper is cut off.
   - **Rotate** – **Left 90°** / **Right 90°** turns the page on the sheet.
   - The page is shown on the right **on the sheet, as it will print** (cropped, filtered, upright, resized and rotated), and its **thumbnail** in the page list changes to the same result. Closing the viewer with **X** after changes asks whether to keep them (OK keeps, Cancel discards), and each adjusted page shows its setting under its thumbnail. All changes are rebuilt from the original page, kept per page, used for pricing, printing and saving, and saved with locked order list items (restored by Recall).
   - The *Filter* Additional Charge is added per page that has a filter other than Original.
6. **Preview** (Preview before output): **Use page** and **Skip page** (rotating is done in the page viewer; Copy-mode scans, which have no page viewer, can still be rotated here).

**Print** sends all sheets as one job with the chosen copies and collate setting. After a successful print the **Files list is cleared** (with its page selections, filters, crops and sizes) ready for the next job; the charged items stay in the order list. If the print is cancelled or fails, the files stay.

## Order list & pricing
- **Payment first** (under the tick): Copy and Print jobs are added to the order list and priced but **not printed**.
  The order list shows *Waiting for payment: n print jobs (n sheets)*. **Settle Payment** prints them (in order), then
  saves the transaction and clears the list – from the PC or the phone remote. If a print fails, nothing is settled and
  the unprinted jobs keep waiting. Reprints from Recent jobs wait too (and are charged). Save to File is not held back.
  **New order list** cancels waiting jobs (after confirmation). The setting is kept for this PC.
- **Hold list**: puts the current order list aside – its lines and any jobs waiting for payment – under a name
  (*Customer 1* suggested, or the customer's name) and starts an empty one for the next customer. **Held lists (n) ▾**
  lists them (items, total, waiting prints, time held): **Resume** brings one back (if the current list has lines:
  hold it too and switch, or add the held lines to it), **Discard…** deletes it. Estimates of the job on screen that
  are not locked stay with the screen. Held lists and waiting prints are kept only while the app is open – it asks
  before closing if any are left.
- Tick **Charge jobs to this order list** (top of the order list, right side of the main window) to charge jobs: every finished print or save is added to the order list as a line with its charge in Peso, plus the running **Total**. Jobs done while it is unticked are not charged (lines already on the order list stay).
- **Settle Payment after a job:** while charging is on, every successful **Save to File**, **Copy** or **Print** ends with the question *Also settle payment now?* (item count and total shown). **Yes** settles payment at once (transaction saved, order list cleared); **No** keeps the order list going for more jobs. Cancelled or failed jobs don't ask.
- **Settle Payment** saves the transaction (after confirmation) to `%AppData%\IdCopyStation\Transactions\transactions.csv` and clears the order list. **New order list** clears it without saving (after confirmation).
- **Bluetooth** (in the Files box): tick it to receive files from a phone. Windows' own *Receive files* window opens; on the phone choose **Share → Bluetooth → this PC**. When Windows asks where to save, keep the suggested folder (Documents) or the one set with **Receive folder…**. Each received file is added to the Files list automatically (images, PDF, Word), and the window opens again for the next file. Untick, or close the window, to stop. Pair the phone with the PC once in Windows Settings → Bluetooth & devices.
- Every uploaded file name is a **link**: click it to view all pages of the file. Each page has a small check (checked by default); **uncheck pages** to leave them out of pricing, printing and saving. **Click a page** to set its **Filter** and **Crop** (panel on the right), double-click to see it larger. The selection is kept with locked order list items and restored by Recall; a file already costed on upload is costed again with the new selection.
- Every uploaded file is listed in the Files box by its file name (click a name to view its pages).
- **When items are added:** in Print mode the uploaded files are calculated as soon as they are uploaded (with charging on) and shown in the order list as **Estimate** – Documents one item per file, ID Cards / Booklets one item for the whole upload. When the job **runs successfully** (Print, Copy or Save to File) the estimate is replaced by the final item, **locked**. In **Copy mode** – and in **Print mode until files are uploaded** – the order list shows an **Estimate** of the next job as soon as charging is on, from the selected and ticked options (option, Color/B&W, copies, paper size, 600 dpi, Enlarge): one sheet for ID Cards / Booklets One Side or Back to Back, per page for Multiple Pages and Documents, and "from ₱…" (lowest ink tier) for colour Documents / Extract from Copy. It follows every setting change; when the job runs successfully it is replaced by the final item, locked, priced from what was actually scanned or uploaded. In Print mode, uploading files replaces it with the estimates calculated from the files. A cancelled or failed job adds nothing.
- **Save to File overrides the price:** a saved job is charged with the *Save to File* price per page – also when it replaces an estimate the user locked, or a recalled item.
- **Double-click a line** on the order list to **lock** it (after confirmation): its amount and details are frozen (copies, pricing or setting changes no longer affect it) and the job settings are saved with it (mode, option, scan size, resolution, ADF, filter, enlarge, B&W, preview, paper size, printer, copies, collate and the files). Locked items are highlighted.
- **Double-click a locked item** to **Recall** its settings into the main window – then press **Save to File**, **Copy** or **Print**; that run is not charged again because the item is already in the order list. Or choose **Unlock**.
- **Pricing matrix** opens an editable view of all price matrices (one tab each). **Save** writes them to the pricing files in `%AppData%\IdCopyStation\Pricing\` (one JSON file per matrix, created with starting prices on first run).

| Matrix | Used for | Priced by |
|---|---|---|
| Save to File | Save to File, every mode/option | price per saved page |
| Documents – Color | Copy and Print – Documents, and Extract from Copy, colour | ink-coverage tiers (print-cost-pricing engine CSV) |
| Documents – B&W | Copy and Print – Documents, B&W ticked | **Pricing Options:** *Per Page* (per page × paper size, default) or *Ink Coverage* (its own tier matrix, `documents_bw_printCostMatrix.csv`; B&W pages are measured in grayscale) |
| ID / Booklet – Color | ID Cards and Booklets (both modes), colour | fixed price per page by option – `IDBookletColor.csv`: One Side ₱15 (ID) / ₱20 (Booklet), Back to Back ₱25 / ₱30, Multiple Pages n/a / ₱20 |
| ID / Booklet – B&W | the same options, B&W ticked | per page, per option |
| Additional Charges | extra per charged page (blank pages are free) | **Filter** ₱5 (Print mode with a filter applied), **Scan 600 dpi** ₱5, **Enlarge to 120% (color)** ₱5 |

Printed jobs are charged per page × copies. **Print mode – Documents** (Color or B&W) is costed **as soon as files are uploaded** (File Upload or drag & drop, with charging on): each file is processed like for printing, its pages are priced (Color: ink coverage by the pricing engine; B&W: per page and paper size), and **one order list item per file** (× copies) is added. Changing copies or the pricing updates the amounts; changing paper size, filter, B&W or option re-runs the costing; Clear removes the items. Printing those files does not charge them a second time. 

### Ink-coverage pricing (print-cost-pricing engine)
Colour pages are priced by the bundled **print-cost-pricing** engine (`pricing-engine/scripts/pricing.py` and `price.py`, copied unchanged), so the app's prices match the shop's other pricing tools exactly. Each finished sheet is measured with the engine's rules (built into the program, see below):
- **Ink coverage** = share of the A4 sheet that isn't white (gray < 240), measured on the final sheet as printed.
- The coverage is looked up in a **cost matrix CSV** (engine format: Tier ID, Coverage Range (Min), Coverage Range (Max), Price (₱), Description). A tier covers Min ≤ coverage < Max; the last tier includes 100. Default tiers (from the bundled `printCostMatrix.csv`):

| Tier | Coverage | Price |
|---|---|---|
| tier-1 | 0 – 10% | ₱10 |
| tier-2 | 10 – 25% | ₱15 |
| tier-3 | 25 – 40% | ₱20 |
| tier-4 | 40 – 60% | ₱25 |
| tier-5 | 60 – 80% | ₱30 |
| tier-6 | 80 – 100% | ₱35 |

- **Blank pages** (≤ 0.05 % coverage) are **free and not printed** – in colour and B&W, in every option.
- The ink matrix is *Documents – Color* (Documents and Extract from Copy), edited in **Pricing matrix** and saved as `documents_color_printCostMatrix.csv` in `%AppData%\IdCopyStation\Pricing\` (starts as a copy of the bundled matrix). Tiers must be contiguous from 0 to 100. Change prices there – never in the engine code. ID cards and booklets use the fixed *ID / Booklet – Color* table (`IDBookletColor.csv`, same folder); the engine is still run on them to find blank pages, which are free and not printed.
- Additional charges are added on top of the tier price; copies multiply the page prices.

**No Python needed:** the engine's measuring rules (`pricing.py`) are built into the program in C#: render at 50 dpi in grayscale, a pixel is ink below gray level 240, coverage = inked share × share of the A4 sheet, ≤ 0.05 % = blank (free, not printed), tier min ≤ coverage < max. Only MuPDF's internal image shrinking is approximated (area averaging), so coverage can differ from the Python engine by a few hundredths of a percent – which only matters for a page right on a tier boundary.

**Check it once (optional):** on a PC that has Python + PyMuPDF, save some typical jobs as JPG with *Save to File*, then run
`powershell -ExecutionPolicy Bypass -File tools\verify-ink-engine.ps1 -Folder C:\path\to\jpgs`.
It prices every image with both engines and lists the coverage difference and any page whose tier or blank result differs.

## Recent jobs (reprint within 5 minutes)

**Recent jobs**, under the order list on the right of the main window, shows the last three; click its heading for the
full list. It lists every Copy/Print job that
actually printed, newest first, for 5 minutes each - so if a customer decides they want more copies, or the same
job again, it can be reprinted without rescanning. Save to File jobs aren't listed, since the customer already has
that file.

Each entry shows the option, page count, how many copies printed, and time left; a copies stepper and **Reprint**
button let you print more without touching the scanner, using the same printer and Collate setting as the
original job. **Delete** removes an entry early. After printing, if the Cart is in use you're asked whether to add
a charge for the reprint - the price uses the option/colour/extras from the *original* job, so it stays correct
even if the main window's settings have since changed for the next customer.

Jobs are kept in memory only (the scanned pages as JPEGs, for up to 5 minutes, capped at the 12 most recent) - not
saved to disk, so they're gone if the app is closed or restarted, same as a print queue.

## Account & licence
iScan&Print needs an account and a valid **7-day free trial** or **subscription** (Monthly ₱199, Annual ₱1,990). The licence server is the separate `license-server` project (Supabase).

- **At start-up** a small window checks the licence. With no saved sign-in, the **Account** window opens:
  - **Sign in** (email + password), **Create an account** (agree to the Terms; a code is emailed to confirm the address), and **Forgot password?** (a code is emailed; enter it with the new password).
  - The customer stays signed in; the session is stored encrypted for the Windows user (`%AppData%\IdCopyStation\License`).
- **The first check needs internet.** After that the app works offline until the licence's offline limit (7 days since the last check). It re-checks every 6 hours while running.
- **Locked:** when the trial or subscription has ended (or the PC clock was moved back, or the offline limit passed), **Copy, Print and Save to File** are disabled. Everything else still works (settings, cart, pricing).
- The status – *Free trial – 5 days left*, *Monthly plan – active until Dec 23, 2026*, *Free trial ended* – is shown in **About**. When the licence has ended, the right screen (Subscribe, or the other-PC prompt) opens at start-up.
- **Subscribe** window: Monthly and Annual plans, a **QR Ph** button that shows the selected plan's payment QR code **with the amount already in it** (`Assets\qrph-monthly.png` / `qrph-annual.png`), the payee name and the amount – payable with GCash, Maya or a bank app. If a price changes, run `python tools\make-payment-qr.py --static Assets\qrph-static.jpg --monthly <price> --annual <price> --name "GP XEROX AT PRINT"` to make new codes (keep `qrph-static.jpg`, your original code), then the amount and **reference number** of the payment. It is sent to XIS Systems as *pending*; once approved (`admin.ps1 approve <id>`) the app unlocks at the next check, or at once with **Check now**. A rejected payment shows the reason.
- **Account in use on another PC:** one PC per account. The app lists the account's PCs and can **release** one (up to 3 moves in 30 days).
- **About** shows the licence status (and a payment waiting for confirmation), with **Subscribe…** / **Renew…** and **Sign out**.
- On the Subscribe screen the **amount paid is fixed** to the price of the selected plan.

**Before publishing**, fill in `LicenseSettings.cs`: the Supabase URL and anon key, the licence public key (`license-public-key.txt`), the **update public key** (`update-public-key.txt`, a separate key – see the license-server README), and your GCash / Maya / bank details and support contact. A **Release** build that still has the placeholders refuses to start; a **Debug** build (`dotnet run`) runs unlocked for development.

### Prices and colours follow the account
The **Pricing matrix** and **Interface color** are kept with the account (license server, `account-settings`), so
every PC signed in to the same account uses the same prices:
- **New account:** default prices and the Default colours. (A PC that held another account's prices is reset to the
  defaults; prices set up on a PC before this version become the account's prices, so a shop's existing prices are not lost.)
- **Account already used on another PC:** after sign-in (*Loading your prices and settings…*) this PC gets that
  account's prices and colours.
- Saving the Pricing matrix or Interface color sends the change to the account; other PCs pick it up within 15
  minutes (and at their next start). If two PCs change them at the same time, the later save wins. Changes made
  offline are sent when the PC is back online.
- Each PC keeps its own scanner, printer, phone-remote pairing, Bluetooth folder, recent jobs and transactions.
- `%AppData%\IdCopyStation\account.json` records which account the local prices belong to.

## Phone remote (same Wi-Fi)

A phone on the shop's Wi-Fi can work the main window, so you don't have to walk back to the keyboard between scans.

**Turn it on:** click **Phone remote** at the bottom right of the main window (status bar) → tick **Phone remote on** → scan the QR code
with the phone's camera. The page opens in the phone's browser; use **Add to Home screen** to keep it as an app.
It stays on (and paired) the next time iScan&Print starts.

**On the phone** – one compact screen laid out like the main window:
- **Copy | Print** and **Color | B&W** side by side; the four tiles (**Documents**, **Booklets**, **ID Cards**,
  **Extract From Copy**) in a 2 × 2 grid; one row of options – **2in1**, **120%**, **Collate**, **Density** (tap:
  Normal → Darker → Lighter) and the paper size; the instruction (with where the copy will print).
- **Scan** (folded, with a one-line summary): scan size, 300 | 600 dpi and ADF. **Order list** (folded, showing items and
  total): charge on/off, the lines, Total, Settle Payment, New order list. The Files line with **Clear** in Print mode / Extract.
- Fixed at the bottom: **− copies +**, the big **Copy** / **Print** button and **Printer** – tap it to choose another
  printer installed on the PC (the same list as the printer name in the main window).

- Questions the PC asks during a job (turn the ID over, next page, settle payment now?, errors) appear on the phone and on
  the PC; answer on either one.
- Jobs started from the phone **skip the preview window**. Save to File is not on the phone (use it on the PC).
- Uploading files, the page viewer (filter, crop, rotate), scanner choice and the pricing matrix stay on the PC.

**First time on a PC:** Windows asks whether to allow iScan&Print on networks → tick **Private networks** and click
**Allow** (needs an administrator once). The PC's Wi-Fi/Ethernet must be set to **Private** (Settings → Network &
internet → your network). If the phone still can't open the page, check both are on the same Wi-Fi (not a guest network).

**Security:** the page is only answered for addresses on the local network, and every request needs the pairing key
from the QR code (128-bit, encrypted for the Windows user in `%AppData%\IdCopyStation\remote.json`). 20 wrong keys from
one address lock it out for a minute. **New pairing code** in the Phone remote window disconnects every paired phone.
The connection is plain HTTP on the shop network (port 8765), so use a Wi-Fi with a password.

**If the PC's address changes** (the router gives it a new one), scan the QR code again. To avoid this, reserve the
PC's address in the router (DHCP reservation).

Code: `Remote\` (server, settings, QR window, phone-answerable messages, page files in `Remote\web\`) and
`MainForm.Remote.cs` (what the phone sees and what its buttons do).

## Customers' files on the shop PC
Customers' documents are not kept on the PC: Word files converted to PDF are deleted when the Files list is
cleared (Clear, or automatically after Print), when the app closes, and at the next start after a crash.
With **Delete received files after use** (in the Files box, on by default), files that arrived by Bluetooth are
deleted the same way. Files added with File Upload or drag & drop are never deleted – they belong to the shop.

## Automatic updates
At start-up the app reads the website's signed update file (`LicenseSettings.UpdateManifestUrl`). When a newer
version exists it shows **Update now / Later** with the release notes (**Update now / Exit** for a required
update), downloads the new `iScanPrint.exe`, checks its signature and SHA-256, replaces itself and restarts.
*About → Check for updates* checks on demand. Only the published `iScanPrint.exe` updates itself, and its
folder must be writable. Publishing a release: see `website\README.md`.

## Save to File
A pop-up asks for the **folder** and the **type**. It starts in the **Default save folder** when one is set
(**Settings → Default save folder → Choose…**; *Don't use a default folder* goes back to the last folder used); jobs
saved from the phone remote go there without asking.
- **PDF** – one file `Scan_yyyyMMdd_HHmmss.pdf`; multiple scans/pages become a multi-page PDF (each page keeps its paper size).
- **JPG** – one image per sheet: `Scan_yyyyMMdd_HHmmss.jpg`, or `…_01.jpg`, `…_02.jpg`… for multiple.

## Proof of authorship

Besides the visible copyright (Properties → Details, and About iScan&Print), the app carries a hidden
authorship mark, split into three pieces kept apart in different files (`Ownership.cs`, `LicenseService.cs`,
`UpdateService.cs`) and only combined at the moment it's used:
- written into the **Creator** field of every PDF the app saves, so it travels in customers' own files, not just the program;
- sent as a header on every licence and update check, visible in your own Supabase function logs.

Nothing shipped inside a program is truly impossible to remove by someone skilled enough with the exe on their
own PC. What actually survives a full hack is kept outside the program:

- `tools\generate-ownership-key.mjs` – run **once** to make a private key that only you hold.
- `tools\sign-provenance.mjs` – run after each release. It hashes every file in the project, signs
  `{date, version, hash}` with that key, and appends the signed record to `tools\provenance-log.jsonl`
  (kept for yourself – don't ship it in the app, and don't put the private key next to it in a public repo).
  `node tools\sign-provenance.mjs --verify` checks every record's signature and whether the project on disk
  still matches the latest one.

A signed record only proves something if its **date** can't be disputed later, so after signing, back the new
line up somewhere with its own independent timestamp: email it to yourself, paste it into a note on a service
you don't control the clock of, or use a free service like OpenTimestamps.org (stamps a hash into the Bitcoin
blockchain without revealing your code). That record - not the hidden mark above - is what you'd show to prove
you held this exact code before anyone else had a copy of it.

## Notes / limitations
- The first installed scanner is selected at start-up, so its name and (if it has a feeder) the ADF option show straight away; click the scanner name to choose another. If none is found, the name reads *None found – click to choose*.
- **Copies are 100 % of the original**: no layout margin and no padding around detected originals. Copy mode – Documents places the scan at its real size (reduced only if it is larger than the selected paper). Make sure the printer driver's own "Fit to page / Shrink" option is off. Content in the printer's unprintable edge (usually 3–5 mm) is not printed, but the image is not shrunk.
- Copy mode keeps originals the way they were placed (skew is removed); use the preview's rotate buttons if needed.
- Keep the scanner lid **closed** (white or black lids are both handled).
- Extract from Copy assumes an uploaded image shows a full A4/Letter page (used for real-world size).
- Print mode works best with the whole page visible and some contrast against the background. OCR orientation works best for languages installed in Windows (Settings → Time & language → Language).
- Copy mode and ID layouts print on A4; Documents use the selected paper size. If the printer driver has no matching paper, a custom size is requested.
- ID cards from photos have no real scale, so they are printed at standard ID-1 size (×1.2 when enlarged).
