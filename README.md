# SJUOZ Word2LaTeX — Windows programı

Science Journal of University of Zakho (SJUOZ) için makale (manuscript) ve kapak mektubu (cover
letter) dosyalarını dergi biçiminde **LaTeX (.tex)**, **PDF** ve **Word (.docx)** dosyalarına çevirir.
Editör için kontrol raporu, Crossref/JATS XML ve BibTeX de üretir.

## İndirme

**[En son sürümü indirin](https://github.com/rzgarzeyrek-star/sjuoz-word2latex-program1/releases/latest)**
→ `SJUOZ-Word2LaTeX-Windows-….zip` dosyasına tıklayın. GitHub hesabı gerekmez.

## Kurulum

1. Zip'i bir klasöre çıkarın (sağ tık → **Tümünü ayıkla**).
2. PDF üretmek için **MiKTeX** kurun: https://miktex.org
   (Kurulu değilse `.tex` ve zip yine üretilir; zip'i Overleaf'e yükleyip PDF alabilirsiniz.)
3. Windows "bilgisayarınızı korudu" derse: **Ek bilgi** → **Yine de çalıştır**.

## Kullanım

**Pencereli:** `SJUOZ-Word2LaTeX.exe`'ye çift tıklayın, makaleyi ve kapak mektubunu seçin; cilt,
sayı, ay, ilk sayfa ve tarihleri girin; **Dönüştür**'e basın.

**Komut satırı:**

```
sjuoz-word2latex.exe makale.docx kapak.docx --volume 14 --issue 4 --year 2026 --month October ^
    --first-page 571 --received "June 2, 2026" --accepted "October 4, 2026" --published "October 20, 2026"
```

Girdi olarak Word (`.docx`, `.doc`), LaTeX (`.tex`, `.zip`) ve PDF verilebilir. Sonuç makale
numarasıyla adlandırılmış klasöre çıkar: `.pdf`, `.docx`, `.tex` ve `_kontrol_raporu.html`. Her
çıktıdan sonra kontrol raporuna bakın; "HATA" varsa PDF'i dikkatle kontrol edin.
