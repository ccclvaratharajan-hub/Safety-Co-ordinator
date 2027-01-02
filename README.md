# Safety Coordinator V2.4 — Forms and print

## Install the update

1. In the existing app, use START → Backup to download your encrypted backup.
2. Extract the ZIP. Upload **all extracted files and the complete assets folder** to the root of `Safety-Co-ordinator`, alongside the existing index.html. Do not upload the ZIP itself. README.md can be uploaded too.
3. Commit the upload. Keep the existing GitHub Pages setting. Open the same app URL and press Ctrl+Shift+R once after deployment.
4. Use the existing login. This update retains the existing credential parameters and browser database; it does not reset projects or ELU data.

The package has 15 root files and one assets folder containing 10 files. Every encrypted document pack is below 6 MB. Keep all 11 `.enc` files; the index alone does not contain the documents.

## Where the documents are

| App section | Supplied material |
| --- | --- |
| RA, SWP & Methods | All 141 RA Word originals, same-layout printable PDFs, blank/typed copies, the 141-item master register, and the earlier 104-item / 277-page register clearly identified separately |
| Workers & Training | Heat Stress Management Training; Work at Height Worker Training; full Safety Induction Course pack |
| WAH & Temporary Works | Scaffold Erector; Scaffold Supervisor; Work at Height Assessor appointments; relevant training cross-links |
| Health & Environment | Heat Stress Management Training cross-link |
| Toolbox & Meetings | Safety Induction Course cross-link |
| Reports & Audits | This selected project’s saved typed forms and uploads, plus the supplied source/template list |

There are 149 source documents: 141 RA files, six training/appointment/induction forms and two registers. There are 147 blank/typed templates. Source originals are retained byte for byte; originals are available in the existing MOE · T16 workspace. New projects use the common blank templates and keep their own saved data.

## Handwriting or typing in the same form

- **Blank copy → Print blank:** print the form and complete it by hand. It retains headings, table lines, training material and RA hazards/control measures. Only variable particulars are cleared. Source approval/signature images are removed from blank RA particulars.
- **Type & print:** click a blank field and type. Existing mapped fields highlight on hover. You can also click another empty area to create a text box, resize it, change text size or use Bold. “Remove text” removes the selected typed box.
- **Save draft:** keeps the typed copy inside the selected project. Open it again from that module’s register, or Reports & Audits → Open / Print → Open typed form.
- **Print / PDF:** opens the complete printable PDF. Use the PDF viewer’s Print button or Ctrl+P to print, or download the PDF. All original page sizes, orientation and page counts are retained. A small company-logo band is reserved above the content, so print content is slightly scaled to fit.
- Repeated RA header fields entered through the mapped fields are copied to the corresponding repeated headings in that RA.
- Blank printing does not erase the saved typed draft. Original files and templates stay separate from drafts.

The PDF text entry currently uses English/Latin text. Enlarge a text box when a long value does not fit. A typed name is a working entry and does not create an authorised signature or approval.

## Uploads and reports

Use the relevant module → New draft → choose a file → Save record. Open the record for **Print record**, **View / Print attachment** and original download.

- PDF: logo on every print page; Type on PDF can add text to an uploaded blank PDF and save it with the project. Existing content in an uploaded PDF is retained: upload a blank source if you need a handwriting template.
- Word DOCX: browser preview with original download; you can type in the preview and print that session’s copy. Save the resulting PDF to keep it. Complex Word layout can reflow in browser printing; upload a PDF when exact future-upload pagination is essential. The supplied documents already have pre-rendered PDFs.
- JPG, PNG, WEBP: printable with company logo.
- TXT / CSV: readable text print.
- XLSX: basic sheet-data preview and print; original Excel download is retained. Complex workbook formatting, formulas and Excel date styles are not reproduced in this data preview.

All generated PDF prints include the supplied Shin Khai logo on every page. Register/report HTML prints include the company header. In browser HTML printing, disable browser headers and footers if you do not want the URL/date printed.

## Storage

Project records, attachments and saved typed fields remain encrypted in this browser’s IndexedDB. There is no cloud sync. Use START → Backup regularly. Keep the app password and this update’s document packs with your backup. The source document packs are encrypted for the existing app login; private originals are not included as readable Word/PDF files in the public GitHub upload.

No source RA safety content has been rewritten or newly approved by this update. Review notes from the earlier submitted-RA review remain separate.
