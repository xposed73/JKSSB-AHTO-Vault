# 03. MS Office Suite — Word, Excel, PowerPoint & Access (Shortcuts + Formulas!)

*(Syllabus 5.v — GUARANTEED 8–12 Marks out of 30!! Memorize every shortcut & function!)*

## 1. Universal & File Extensions Cheat Table
| Application | Modern Extension (2007+) | Legacy Extension (97–2003) | Macro / Template |
|---|---|---|---|
| **MS Word** | **`.docx`** | `.doc` | `.docm` / `.dotx` |
| **MS Excel** | **`.xlsx`** | `.xls` | `.xlsm` / `.xltx` |
| **MS PowerPoint** | **`.pptx`** | `.ppt` | `.pptm` / `.potx` |
| **MS Access** | **`.accdb`** | `.mdb` | `.accde` |
| **PDF** | **`.pdf`** | — | Portable Document Format |
| **Rich Text / Plain** | `.rtf` / `.txt` | — | — |

---

## 2. **MS Word** (Word Processor)
- **Essential Components:** Ribbon, Quick Access Toolbar, Ruler, Status Bar, Header/Footer, Footnote (bottom of page) vs Endnote (end of doc/section).
- **Views:** Print Layout (default), Read Mode, Web Layout, Outline, Draft.
- **Key Features:** **Mail Merge** (batch letters/labels from data source), **Track Changes**, **Drop Cap** (large initial capital letter), **Watermarks**, **Macros**, **Thesaurus (`Shift+F7`)**, **Spell Check (`F7`)**, **Format Painter**, **Page Break (`Ctrl+Enter`)**, **Subscript (`Ctrl+=`)**, **Superscript (`Ctrl+Shift++`)**.
- **Default Font / Size:** Modern MS Word: *Aptos (12 pt)* / *Calibri (11 pt)* (older: *Times New Roman 12 pt*).
- **Zoom Range:** **10% to 500%**. **Margins default:** 1 inch all sides.
- **Alignment:** Left (`Ctrl+L`), Center (`Ctrl+E`), Right (`Ctrl+R`), **Justify (`Ctrl+J`)**.
- **Line Spacing:** Single (`Ctrl+1`), Double (`Ctrl+2`), 1.5 (`Ctrl+5`).
- **Change Case (`Shift+F3`):** Cycles *lowercase / UPPERCASE / Title Case*.
- **Must-Know Shortcuts:**
  - `Ctrl+N` (New), `Ctrl+O` (Open), `Ctrl+S` (Save), **`F12` (Save As)**, `Ctrl+P` (Print)
  - `Ctrl+Z` (Undo), **`Ctrl+Y` (Redo)**, `Ctrl+X` (Cut), `Ctrl+C` (Copy), `Ctrl+V` (Paste)
  - `Ctrl+A` (Select All), `Ctrl+F` (Find), **`Ctrl+H` (Replace)**, `Ctrl+G` (Go To), **`Ctrl+K` (Insert Hyperlink)**
  - `Ctrl+B` (Bold), `Ctrl+I` (Italic), `Ctrl+U` (Underline), **`Ctrl+Shift+D` (Double Underline)**
  - `Ctrl+]` / `Ctrl+[` (Increase/decrease font size by 1 pt) · **`Ctrl+Shift+>` / `<`** (step size)

---

## 3. **MS Excel** (Spreadsheet Software)
- **Structure:** Workbook contains Worksheets. Columns = Letters (`A, B, ..., XFD` = **16,384 columns**); Rows = Numbers (`1 to 1,048,576 rows`).
- **Cell Address:** Column + Row (e.g., `B5`). Intersection of row & column = **Cell**. Active cell shown in **Name Box**.
- **Cell References (HUGE Exam Favorite!):**
  - **Relative:** `A1` (changes when copied/dragged)
  - **Absolute:** **`$A$1`** (locked row & col — toggle with **`F4`**!)
  - **Mixed:** `$A1` (col locked) or `A$1` (row locked)
- **Formula Rule:** ALWAYS starts with **`=`** (equal sign)!
- **Top Excel Functions:**
  - `=SUM(A1:A5)` · `=AVERAGE(A1:A5)` · `=MIN(...)` · `=MAX(...)`
  - `=COUNT(A1:A10)` (counts **numeric** cells only!) vs **`=COUNTA(...)`** (counts all **non-empty** cells!) vs `=COUNTBLANK(...)`
  - `=IF(logical_test, value_if_true, value_if_false)`
  - `=VLOOKUP(lookup_val, table_array, col_index, FALSE)` · `=HLOOKUP(...)` · `=XLOOKUP(...)`
  - `=CONCAT` / `=CONCATENATE` · `=LEN("AHTO")` → `4` · `=TRIM(...)` · `=UPPER(...)` · `=LOWER(...)`
  - `=TODAY()` (current date) · `=NOW()` (date + time) · `=ROUND(3.14159, 2)` → `3.14`
  - `=MOD(10, 3)` → `1` (remainder) · `=SUMIF(...)` · `=COUNTIF(...)`
- **Excel Errors (Memorize!):**
  - `#DIV/0!` (divide by zero) · `#REF!` (deleted/invalid cell reference) · `#NAME?` (misspelled function name) · `#VALUE!` (wrong data type) · `#N/A` (lookup value not found) · **`######`** (column too narrow to display number!).
- **Key Shortcuts:** `F2` (Edit active cell), **`Ctrl+;`** (Insert current date), **`Ctrl+Shift+;`** (Insert current time), `Alt+=` (AutoSum), `Ctrl+Space` (Select column), `Shift+Space` (Select row), `Ctrl+1` (Format Cells), `F11` (Create Chart on new sheet), `Ctrl+~` (Show formulas), `Ctrl+PageUp/PageDown` (Switch sheets).
- **Zoom Range:** **10% to 400%**. **PivotTable:** Summarizes large datasets quickly! **Conditional Formatting:** Highlights cells by rule.

---

## 4. **MS PowerPoint** (Presentation Software)
- **Unit:** **Slide**. Layouts (Title Slide, Title & Content, Blank, etc.). **Slide Master:** Controls global theme, font, logo across ALL slides.
- **Views:** Normal, Slide Sorter, Notes Page, Reading View, **Slide Show**.
- **Transition** (effect *between slides*) vs **Animation** (effect *on objects inside a slide*).
- **Shortcuts:**
  - **`Ctrl+M`** = **Insert NEW Slide** *(NOT `Ctrl+N`, which creates a new Presentation! Classic JKSSB trap!)*
  - **`Ctrl+D`** = Duplicate selected slide/object
  - **`F5`** = Start slideshow **from Beginning**
  - **`Shift+F5`** = Start slideshow **from Current Slide**
  - `Esc` = End slideshow · `B` / `W` = Black / White screen during slideshow!
- **Zoom Range:** **10% to 400%**. **Handout:** Printed thumbnails of slides (1, 2, 3, 4, 6, or 9 per page).

---

## 5. **MS Access** (Relational Database Management System — RDBMS)
- **4 Core Objects:**
  1. **Tables** (store data in **Rows = Records/Tuples** & **Columns = Fields/Attributes**)
  2. **Queries** (retrieve/filter/update data using **SQL** or Design Grid)
  3. **Forms** (user-friendly data-entry screens)
  4. **Reports** (formatted printable summaries)
  *(Plus Macros & Modules for automation.)*
- **Keys:**
  - **Primary Key:** **Uniquely identifies** each record; **NO duplicates & NO NULL values!**
  - **Foreign Key:** Links one table's field to another table's Primary Key (enforces **Referential Integrity**).
  - **Candidate Key** / **Composite Key** (2+ fields combined as primary key).
- **Data Types:** Short Text (≤255 chars), Long Text/Memo, Number, Currency, Date/Time, **AutoNumber**, Yes/No (Boolean), OLE Object, Hyperlink, Attachment.
- **Views:** **Datasheet View** (enter/view rows) vs **Design View** (define fields, types, Primary Key).
- **Relationships:** One-to-One (1:1), One-to-Many (1:M — most common!), Many-to-Many (M:M via junction table).
- **SQL Quick Basics:** `SELECT`, `FROM`, `WHERE`, `INSERT`, `UPDATE`, `DELETE`, `CREATE`, `DROP`, `ORDER BY`, `GROUP BY`.
