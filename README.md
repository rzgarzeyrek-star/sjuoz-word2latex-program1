# SJUOZ Word2LaTeX — Windows program

Converts a manuscript and its cover letter for the Science Journal of University of Zakho (SJUOZ)
into the journal layout as **LaTeX (.tex)**, **PDF** and **Word (.docx)**. It also writes a check
report for the editor, Crossref/JATS XML and BibTeX.

## Download

**[Download the latest release](https://github.com/rzgarzeyrek-star/sjuoz-word2latex-program1/releases/latest)**
→ click `SJUOZ-Word2LaTeX-Windows-….zip`. No GitHub account is needed.

## Setup

1. Extract the zip into a folder (right-click → **Extract All**).
2. To produce PDFs, install **MiKTeX**: https://miktex.org
   (Without it the `.tex` and zip are still produced; upload the zip to Overleaf to get the PDF.)
3. If Windows says "Windows protected your PC": **More info** → **Run anyway**.

## Usage

**Easiest:** double-click `SJUOZ-Convert.bat`. One panel opens: choose the manuscript and the cover
letter, fill in volume, issue, year, month, first page, article ID and dates, and press **Convert**.
You can also drag the two Word files onto `SJUOZ-Convert.bat`; the panel then opens with them
already chosen. `SJUOZ-Word2LaTeX.exe` opens the same panel.

**Command line:**

```
sjuoz-word2latex.exe manuscript.docx cover.docx --volume 14 --issue 4 --year 2026 --month October ^
    --first-page 571 --received "June 2, 2026" --accepted "October 4, 2026" --published "October 20, 2026"
```

Input can be Word (`.docx`, `.doc`), LaTeX (`.tex`, `.zip`) or PDF. The result goes into a folder
named after the article ID: `.pdf`, `.docx`, `.tex` and `_check_report.html`. Look at the check
report after every conversion; if it says "ERROR", check the PDF carefully.
