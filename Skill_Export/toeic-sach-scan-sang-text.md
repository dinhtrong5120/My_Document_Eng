---
name: toeic-sach-scan-sang-text
description: Chuyển sách TOEIC dạng PDF scan thành tài liệu học dạng chữ - mỗi đề một file SCRIPT_TESTn.txt (lời thoại, phương án A-D, ANSWER KEY) và file .md chép đầy đủ bài học, từ vựng, mẹo (kiến thức viết bằng tiếng Anh thì dịch sang tiếng Việt). Dùng skill này mỗi khi người dùng đưa PDF sách TOEIC/luyện nghe tiếng Anh (Tomato, Rainbow, ETS, Hackers, Economy...) và muốn "tạo file txt nội dung bên trong", "chép script ra txt", "làm giống Rainbow/Tomato", "tạo file tổng hợp", "chép lý thuyết ra md", lấy audio script hay đáp án từ sách scan, kể cả khi họ không nói đến OCR. Không dùng để xóa watermark, xoay trang hay cắt lề PDF.
---

# Sách TOEIC scan → TXT và MD

Đầu ra là tài liệu người dùng sẽ **học thuộc**, nên một từ sai hay sót gây hại hơn nhiều so với việc làm chậm. OCR cho ra
bản nháp nhanh; phần giá trị của skill là các bước soi lại với ảnh trang sách. Trả lời người dùng bằng tiếng Việt.

Cần: Windows có gói OCR tiếng Anh, Python với `pymupdf pillow numpy winsdk`. Chạy script từ thư mục `scripts/` của skill
bằng đường dẫn đầy đủ. Đặt mọi file trung gian (gọi là `OUT` bên dưới) ở thư mục tạm, không để trong kho của người dùng.

> **Bản một file.** Toàn bộ skill nằm trong file này: hướng dẫn ở trên, nội dung file định dạng và các script Python ở
> mục "Phụ lục" cuối file. Đường dẫn `references/...` và `scripts/...` trong bài trỏ tới các file ở Phụ lục.

## 0. Chuẩn bị (làm một lần)

1. Tách các file ở Phụ lục ra thư mục làm việc. Lưu đoạn sau thành `tach.py` rồi chạy `python tach.py FILE_NAY.md THU_MUC`:

```python
import os, re, sys
t = open(sys.argv[1], encoding='utf-8').read()
for p, s in re.findall(r'^<!-- FILE: (\S+) -->\n~~~~\w*\n(.*?)^~~~~$', t, re.S | re.M):
    f = os.path.join(sys.argv[2], p); os.makedirs(os.path.dirname(f), exist_ok=True)
    open(f, 'w', encoding='utf-8', newline='\n').write(s); print(f)
```

2. Cài thư viện: `pip install pymupdf pillow numpy winsdk`.
3. Điều kiện để làm đúng quy trình: AI phải **chạy được lệnh trên máy Windows** và **xem được ảnh**. Nếu không:
   - Không phải Windows: `ocr()` trong `common.py` không chạy; thay bằng OCR khác (ví dụ Tesseract), giữ nguyên dạng trả về.
   - Không chạy được lệnh: đọc trực tiếp ảnh từng trang rồi chép theo định dạng ở Phụ lục, và nói rõ các bước kiểm tra bằng
     script đã bị bỏ qua.
   - Không xem được ảnh: không làm được bước soi lại, nên đừng coi bản OCR là bản hoàn chỉnh.
4. Lưu ý: `page_gray` ưu tiên ảnh gốc nhúng trong PDF. Có sách quét đen trắng cho ra **ảnh âm bản** (nền đen, chữ trắng) khi
   lấy kiểu này. Xem thử một trang trước; nếu bị âm bản thì render trang bằng `page.get_pixmap()` thay cho ảnh gốc.

## 1. Khảo sát

1. Xem kho hiện có: tìm bộ mà người dùng bảo làm giống (ví dụ `Rainbow_TOEIC/`), đọc một file TXT và MD mẫu. Mẫu trong kho
   được ưu tiên hơn [references/dinh_dang.md](references/dinh_dang.md) nếu hai bên khác nhau.
2. `python sheet.py sach.pdf OUT` ghép cả sách thành vài ảnh lớn. Nhìn ảnh để ghi lại số trang PDF của: bài học, các đề,
   bảng đáp án, phần Audio Scripts, các trang mẹo. Nếu PDF đã có lớp chữ thì trích thẳng, không cần OCR.
3. Số trang in trong sách thường lệch số trang PDF, và **độ lệch có thể đổi giữa sách**. Xem số in ở vài trang rải rác trước
   khi ghi "tr. N".

## 2. Lời thoại → TXT

```
python ocr_pages.py sach.pdf OUT --pages 208-252          # khoảng 1 giây/trang; OCR 2 lần với độ nét khác nhau
python review.py OUT                                      # ảnh review_N.png + review.txt
python parse_part12.py OUT --start 208 --pages-per-test 3 --tests 15
```

- `ocr_pages.py` đánh dấu dòng khi hai lần đọc khác nhau, khi có vệt mực giữa hai từ mà OCR không đọc (từ bị sót), hoặc khi
  một lần đọc thấy dòng mà lần kia không. Cần cả hai kiểu kiểm tra: đã gặp câu mà cả hai lần OCR cùng bỏ sót một từ
  (*Basketball is **my** favorite*).
- **Mở từng ảnh `review_N.png`** và so với `review.txt`. Đừng bỏ qua dòng trông có vẻ đúng ngữ pháp: *A lease would be
  better* đọc rất ổn nhưng sách in *A **shorter** lease*.
- `parse_part12.py` dành cho bố cục Part 1 + Part 2, hai cột, mỗi đề có số trang cố định. Nhiều sách in đáp án đúng bằng
  **chữ nhạt màu hơn** trong phần script (`--key light`); sách in đậm đáp án thì dùng `--key dark`; không phân biệt thì
  `--key none`. Mục báo `BAD` thường do hai phương án dính nhau hoặc sót một phương án: cắt ảnh trang ra xem.
- Sách có Part 3–4 hoặc bố cục khác: vẫn dùng `ocr_pages.py` và `review.py`, rồi viết script ghép riêng dựa trên
  `ocr.json`, theo định dạng trong `references/dinh_dang.md`.

**Đáp án:** cắt các bảng đáp án bằng `sheet.py --pages ... --crop ...`, đọc bằng mắt và ghi `answers.json`. Hai nguồn độc lập
(bảng in và màu chữ) khớp nhau thì mới chắc. Khi lệch, xem lại ảnh trước khi kết luận bên nào sai, vì chép nhầm một hàng
trong bảng cũng rất dễ xảy ra.

Ghi mọi chỗ sửa vào `fixes.json` thay vì sửa tay file kết quả, để có thể chạy lại từ đầu:

```
python build_txt.py OUT "kho/Ten_Sach" --title "TEN SACH" --fixes fixes.json --answers answers.json --vocab kho
```

Script không ghi gì khi còn `LOI`. Xử lý hết `XEM LAI` (câu cụt, ký tự lạ) và lướt danh sách `TU MOI`: từ chưa từng gặp
trong kho thường là tên riêng, nhưng đôi khi là lỗi OCR.

## 3. Bài học → MD

Windows OCR không đọc được tiếng Việt, nên hãy đọc trực tiếp ảnh từng trang bài học ở độ phân giải gốc (trích ảnh bằng
`page_gray` trong `common.py`) rồi chép.

- **Chép đầy đủ, đừng tóm tắt.** Người dùng từng trả lại bản rút gọn với nhận xét "rút ngắn quá rồi, chép lại cũng được mà".
  Giữ theo thứ tự từng Lesson: câu mẫu, mọi phương án, trọn vẹn lời giải thích, câu đáp khác, toàn bộ từ vựng, ví dụ, mẹo.
- **Kiến thức viết bằng tiếng Anh thì dịch sang tiếng Việt rồi mới ghi vào .md** (xem mục "Dịch" bên dưới).
- Tên file `TONG_HOP_PART1_PHOTOGRAPHS.md`, `TONG_HOP_PART2_QUESTION_RESPONSE.md`... chỉ cho các Part sách có.
- Ảnh trong sách thay bằng một dòng mô tả in nghiêng.
- Sách in sai hoặc dịch lệch: giữ nguyên chữ của sách và thêm `> **Ghi chú thêm:** ...` ngay dưới. Người đọc cần phân biệt
  được đâu là sách, đâu là phần thêm vào. Chỉ ghi chú khi chắc chắn.
- Phần bổ sung ("Gặp lại trong đề", "Ôn nhanh") để cuối file và ghi rõ là bổ sung. Câu dẫn từ đề phải khớp với script và
  đáp án: kiểm tra bằng script, đừng dẫn theo trí nhớ.

```
python check_md.py sach.pdf "kho/Ten_Sach/TONG_HOP_PART1_PHOTOGRAPHS.md" --pages 7-16
```

Dòng `THIEU?` có lẫn tiếng Việt bị OCR đọc sai (*stacks of plates chbng dia*) là báo nhầm; dòng tiếng Anh sạch thì xem lại.
Script chỉ kiểm tra được phần tiếng Anh, nên phần tiếng Việt phải tự đọc lại.

### Dịch

Người dùng học bằng tiếng Việt, nên lời giảng phải đọc hiểu được ngay; còn câu tiếng Anh là thứ cần học nên phải giữ.

| Nội dung trong sách | Ghi vào .md |
|---|---|
| Quy tắc, lời giải thích, Note, mẹo, bẫy, hướng dẫn làm bài, tiêu đề mục | Tiếng Việt, không kèm nguyên văn tiếng Anh |
| Thuật ngữ ngữ pháp | Tiếng Việt, kèm tiếng Anh trong ngoặc ở lần đầu mỗi bài: *hiện tại hoàn thành (present perfect)* |
| Câu ví dụ, câu mẫu, script, từ vựng | Giữ tiếng Anh, thêm nghĩa tiếng Việt: `I have been to Japan. – Tôi đã từng đến Nhật.` |
| Câu sai sách đưa ra làm ví dụ (X) | Giữ tiếng Anh, ghi câu đúng nếu sách có, không dịch câu sai |
| Bài tập và phương án | Giữ tiếng Anh, không dịch, vì dịch sẽ lộ đáp án |
| Phần sách đã có sẵn bản tiếng Việt | Dùng bản của sách, không dịch lại |

- Dịch đủ từng ý, đừng nhân lúc dịch mà rút gọn hay thêm ý mới. Dịch theo nghĩa cho tự nhiên, không dịch từng chữ.
- Từ đang được dạy nằm trong lời giảng thì giữ tiếng Anh: *Dùng **since** với mốc thời gian, **for** với khoảng thời gian*.
- Chữ mờ không đọc được thì ghi `[chữ mờ]`, đừng đoán rồi dịch như thể đọc được.
- Khối nguồn đầu file ghi rõ: *Lời giảng dịch từ tiếng Anh, không phải bản dịch chính thức của sách.*
- File TXT (script, đề, đáp án) luôn giữ nguyên tiếng Anh.

Thứ tự làm: chép nguyên văn tiếng Anh ra bản nháp trong `OUT` → chạy `check_md.py` trên **bản nháp** cho hết dòng sót → dịch
bản nháp thành file .md trong kho. Chạy trên bản đã dịch thì mọi dòng lời giảng đều bị báo `THIEU?`, nên không còn tác dụng.
Dịch xong, so lại số mục, số ví dụ và số câu bài tập với bản nháp để chắc không rơi mục nào.

## 4. Bàn giao

Nói rõ đã tạo những file nào, đã đối chiếu bằng cách nào, và **điều chưa kiểm tra** (chưa nghe audio, phần tiếng Việt hay
bản dịch chưa rà lần hai...). Không commit khi chưa được yêu cầu. Chỉ xử lý sách người dùng đã có sẵn trên máy và lưu kết quả tại chỗ; đừng
đưa bản chép lên trang công khai.

# Phụ lục: các file kèm theo

## references/dinh_dang.md

<!-- FILE: references/dinh_dang.md -->
~~~~markdown
# Định dạng file

## Chung

UTF-8 không BOM, xuống dòng CRLF, mỗi dòng TXT tối đa 120 ký tự, nháy cong (’ “ ”) trong TXT.

```
Ten_Sach/
├── TEST1/SCRIPT_TEST1.txt
├── TEST2/SCRIPT_TEST2.txt
├── TONG_HOP_PART1_PHOTOGRAPHS.md
└── TONG_HOP_PART2_QUESTION_RESPONSE.md
```

## SCRIPT_TESTn.txt

```
TOMATO TOEIC COMPACT PART 1 & 2 - TEST 1 - LISTENING SCRIPT

PART 1

1.
(A) She is riding a moving walk.
(B) She is pulling her luggage along.
(C) She is packing her bags for a trip.
(D) She is lining up at the check-in desk.

PART 2

11. Where can I park my car?
(A) It’s $4 an hour.
(B) Until 6 tomorrow morning.
(C) You’re welcome to leave it in our garage.

PART 3

Questions 41-43 refer to the following conversation.

M: ...

W: ...

41. Câu hỏi?
(A) ...
(B) ...
(C) ...
(D) ...

PART 4

Questions 71-73 refer to the following speech.

Nội dung bài nói...

71. Câu hỏi?
(A) ...

ANSWER KEY

  1 (B)    2 (C)    3 (C)    4 (B)    5 (C)
  6 (A)    7 (B)    8 (C)    9 (D)   10 (C)
```

Số câu của từng Part lấy theo sách (đề cũ: Part 1 có 10 câu, Part 2 có 30 câu; đề mới: 6 và 25). Với đề mới, truyền
`--p1 6 --p2 25` cho `parse_part12.py`.

## File .md

1. Tiêu đề, khối trích dẫn ghi nguồn (Lesson nào, trang nào) và quy ước ký hiệu.
2. Mục lục dùng `<a id="lesson-01"></a>` để link không phụ thuộc dấu tiếng Việt.
3. Mỗi Lesson: Example → mô tả ảnh in nghiêng → bảng từ chú thích → Script (đáp án đúng đánh dấu `*` trong dấu backtick) →
   Solutions → Other Answers → từ vựng → ngữ pháp/bẫy → Samples.
4. Từ vựng đặt trong bảng 4 cột: `Từ | Nghĩa | Từ | Nghĩa`.
5. Mẹo (Tip) → phần bổ sung → danh sách link tới các file TEST để luyện.
6. Lời giảng tiếng Anh ghi bằng tiếng Việt; ví dụ giữ tiếng Anh kèm nghĩa (mục "Dịch" trong SKILL.md):

   ```
   ▶ **Dùng thì hiện tại hoàn thành (present perfect) cho việc đã xảy ra mà không cần nêu rõ thời điểm.**
   - a) I have been to the United States. – Tôi đã từng đến Mỹ.
   ```
~~~~

## scripts/build_txt.py

<!-- FILE: scripts/build_txt.py -->
~~~~python
"""Ap cac cho sua, kiem tra roi ghi TESTn/SCRIPT_TESTn.txt.
  python build_txt.py OUT "THU_MUC_DICH" --title "TOMATO TOEIC COMPACT PART 1 & 2" [--fixes fixes.json] [--answers answers.json] [--vocab repo]
fixes.json  : {"5": {"10": {"C": "...", "D": "...", "key": "D"}, "20": {"q": "..."}}}
answers.json: {"1": "BCCBCABC..."}   chep tu bang dap an in trong sach
"""
import argparse, glob, json, os, re, sys
import common  # stdout utf-8
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('dest'); a.add_argument('--title', required=True)
a.add_argument('--fixes'); a.add_argument('--answers'); a.add_argument('--vocab'); a.add_argument('--force', action='store_true'); a = a.parse_args()
D = json.load(open(a.out + '/draft.json', encoding='utf8')); T = D['tests']; P1 = D['p1']; N = P1 + D['p2']; err = 0
if a.fixes:
    for t, qs in json.load(open(a.fixes, encoding='utf8')).items():
        for n, f in qs.items(): T[t][int(n) - 1].update(f)
ans = json.load(open(a.answers, encoding='utf8')) if a.answers else {}
voc = set()
if a.vocab:
    for f in glob.glob(a.vocab + '/**/*.txt', recursive=True):
        if os.path.abspath(f).startswith(os.path.abspath(a.dest)): continue
        voc |= set(re.findall(r"[a-zé']+", open(f, encoding='utf8', errors='ignore').read().replace('’', "'").lower()))
new = {}; files = {}
for t, Q in T.items():
    L = [f'{a.title} - TEST {t} - LISTENING SCRIPT', '', 'PART 1', '']
    if len(Q) != N: err += 1; print(f'LOI TEST {t}: {len(Q)}/{N} cau')
    for n, i in enumerate(Q, 1):
        if n == P1 + 1: L += ['PART 2', '']
        opts = 'ABCD' if n <= P1 else 'ABC'
        if any(not i.get(x) for x in opts) or bool(i['q']) != (n > P1) or i['key'] not in opts: err += 1; print(f'LOI {t}.{n}: thieu/thua phan', i)
        if t in ans and ans[t][n - 1:n] != i['key']: err += 1; print(f'LOI {t}.{n}: dap an suy ra {i["key"]}, bang in {ans[t][n-1:n]}')
        L += [f"{n}. {i['q']}".strip()] + [f'({x}) {i.get(x, "")}' for x in opts] + ['']
        for s in ([i['q']] if n > P1 else []) + [i.get(x, '') for x in opts]:
            if not re.match(r'^["A-Z0-9$].*[.?!]"?$', s) or re.search(r"[^\w\s.,?!'\"$%:&-]| [.,?]|[a-z][A-Z0-9]|[a-z]\.[a-z]|�", s): print(f'XEM LAI {t}.{n}: {s}')
            for w in re.findall(r"[a-zé']+", s.lower()):
                if voc and w not in voc: new.setdefault(w, []).append(f'{t}.{n}')
        if n > P1 and re.match(r'\d|[a-z]', i['q']): print(f'XEM LAI {t}.{n}: {i["q"]}')
    L += ['ANSWER KEY', '']
    for r in range(0, len(Q), 5): L.append('  '.join(f"{n + 1:3} ({Q[n]['key']})" for n in range(r, min(r + 5, len(Q)))))
    s = '\n'.join(L) + '\n'
    s = re.sub(r'(^|[\s(])"', r'\1“', s, flags=re.M).replace('"', '”').replace("'", '’')
    for x in s.split('\n'):
        if len(x) > 120: print(f'XEM LAI TEST {t}: dong dai {len(x)}:', x[:60])
    files[f'{a.dest}/TEST{t}/SCRIPT_TEST{t}.txt'] = s
if new: print('TU MOI (chua gap trong kho, soi loi OCR):', ', '.join(f"{w} {'/'.join(v)}" for w, v in sorted(new.items())))
if err and not a.force: sys.exit(f'{err} loi, chua ghi file nao. Sua fixes.json roi chay lai.')
for f, s in files.items():
    os.makedirs(os.path.dirname(f), exist_ok=True); open(f, 'w', encoding='utf8', newline='\r\n').write(s)
print('Da ghi', len(files), 'file.')
~~~~

## scripts/check_md.py

<!-- FILE: scripts/check_md.py -->
~~~~python
"""Doi chieu file .md chep bai hoc voi trang sach.
  python check_md.py sach.pdf file.md --pages 7-16
In dong tieng Anh co trong sach ma thieu trong file, bang lech cot, link hong; chuyen file sang CRLF.
"""
import argparse, asyncio, os, re
import pymupdf
from PIL import Image
from common import parse_pages, page_gray, ocr
a = argparse.ArgumentParser(); a.add_argument('pdf'); a.add_argument('md'); a.add_argument('--pages', required=True); a = a.parse_args()
raw = open(a.md, encoding='utf8').read()
def norm(s): return re.sub(r'[^a-z0-9 ]', '', re.sub(r'\s+', ' ', s.lower().replace('ffce', 'ffice'))).strip()
M = norm(raw); EN = set('the a is are to of in on at for you it i my and they we he she this that be with your from have not was were'.split())
async def main():
    d = pymupdf.open(a.pdf)
    for p in parse_pages(a.pages):
        im = page_gray(d, p); im = im.resize((im.width * 2, im.height * 2), Image.LANCZOS)
        for ws in await ocr(im):
            s = ' '.join(w[4] for w in ws); n = norm(re.sub(r'^\W*(\([A-D]\)|[QA] ?:)', '', s)); w = n.split()
            if len(w) > 2 and n not in M and sum(x in EN for x in w) >= 1 and all(ord(c) < 128 or c in '’“”' for c in s): print(f'THIEU? tr. PDF {p}: {s}')
asyncio.run(main())
blk = None
for i, l in enumerate(raw.split('\n'), 1):
    c = l.count('|') if l.lstrip().startswith('|') else None
    if c and blk and c != blk: print(f'LECH COT dong {i}: {l[:80]}')
    blk = (blk or c) if c else None
for l in re.findall(r'\]\(([^)]+)\)', raw):
    if l.startswith('#'): ok = f'id="{l[1:]}"' in raw
    else: ok = l.startswith('http') or os.path.exists(os.path.join(os.path.dirname(a.md) or '.', l))
    if not ok: print('LINK HONG:', l)
open(a.md, 'w', encoding='utf8', newline='\r\n').write(raw)
print('Xong', a.md)
~~~~

## scripts/common.py

<!-- FILE: scripts/common.py -->
~~~~python
"""Ham dung chung: doc anh trang tu PDF scan va OCR bang Windows OCR."""
import io, re, sys
import numpy as np
import pymupdf
from PIL import Image

if hasattr(sys.stdout, 'reconfigure'):
    sys.stdout.reconfigure(encoding='utf-8')

def parse_pages(s):
    out = []
    for part in s.split(','):
        a, _, b = part.partition('-')
        out += range(int(a), int(b or a) + 1)
    return out

def page_gray(doc, p):
    """Anh xam cua trang p (dem tu 1). Uu tien anh goc nhung trong PDF, sac hon anh render."""
    page = doc[p - 1]
    imgs = page.get_images()
    if len(imgs) == 1 and page.rotation == 0:
        im = Image.open(io.BytesIO(doc.extract_image(imgs[0][0])['image'])).convert('L')
        if im.width >= 900 and im.height > im.width:
            return im
    px = page.get_pixmap(dpi=200, colorspace='gray')
    return Image.frombytes('L', (px.width, px.height), px.samples)

def enhance(im, white, gamma):
    a = np.asarray(im).astype(float)
    return Image.fromarray((np.clip((a - 90) / (white - 90), 0, 1) ** gamma * 255).astype('uint8'))

_engine = None
async def ocr(im):
    """Tra ve [[(x, y, w, h, chu), ...], ...] theo tung dong."""
    global _engine
    from winsdk.windows.media.ocr import OcrEngine
    from winsdk.windows.globalization import Language
    from winsdk.windows.graphics.imaging import BitmapDecoder
    from winsdk.windows.storage.streams import InMemoryRandomAccessStream, DataWriter
    if _engine is None:
        _engine = OcrEngine.try_create_from_language(Language('en-US'))
        if _engine is None:
            sys.exit('Windows chua cai goi OCR tieng Anh (en-US).')
    b = io.BytesIO(); im.save(b, 'PNG')
    s = InMemoryRandomAccessStream(); w = DataWriter(s)
    w.write_bytes(b.getvalue()); await w.store_async(); s.seek(0)
    bmp = await (await BitmapDecoder.create_async(s)).get_software_bitmap_async()
    r = await _engine.recognize_async(bmp)
    return [[(q.bounding_rect.x, q.bounding_rect.y, q.bounding_rect.width, q.bounding_rect.height, q.text)
             for q in l.words] for l in r.lines]
~~~~

## scripts/ocr_pages.py

<!-- FILE: scripts/ocr_pages.py -->
~~~~python
"""OCR hai lan moi cot, danh dau dong nghi sai, do do dam chu.
  python ocr_pages.py sach.pdf OUT --pages 208-252 [--cols 2]
Ghi OUT/ocr.json (toa do theo anh goc) va OUT/pages/pNNN.png.
"""
import argparse, asyncio, json, os, re
from multiprocessing import Pool
import numpy as np, pymupdf
from PIL import Image
from common import parse_pages, page_gray, enhance, ocr

def norm(t):
    t = re.sub(r'^\W*[A-D]\W{1,3}(?=\w)', '', t.replace('’', "'").replace('‘', "'"))
    t = re.sub(r'^[^A-Za-z]*\d\S*\s+', '', t).replace('ffice', 'ffce')
    return re.sub(r'\s', '', t).rstrip('.')

async def one_page(pdf, out, p, cols):
    im = page_gray(pymupdf.open(pdf), p); W, H = im.size; gray = np.asarray(im)
    body = im.crop((0, 0, W, int(H * .95)))          # bo chan trang
    A, B = enhance(body, 238, 2.2), enhance(body, 225, 1.3)
    A.save(f'{out}/pages/p{p:03}.png'); res = []
    for c, (l, r) in enumerate([(0, 1)] if cols == 1 else [(0, .52), (.46, 1)]):
        x0 = int(W * l); passes = []
        for src, k in ((A, 2.0), (B, 2.6)):
            q = src.crop((x0, 0, int(W * r), body.height)); q = q.resize((int(q.width*k), int(q.height*k)), Image.LANCZOS)
            ink = np.asarray(q); ls = []
            for ws in await ocr(q):
                y0 = min(w[1] for w in ws); y1 = max(w[1] + w[3] for w in ws); x = ws[0][0] / k + x0
                # hai cot cat chong len nhau: bo phan lan sang tu cot ben canh
                if cols == 2 and ((c == 0 and x > .42 * W) or (c == 1 and x < .47 * W)): continue
                # muc nam giua hai tu (hoac cuoi dong) ma OCR khong doc = tu bi bo sot
                gap = False; ends = [(w[0], w[0] + w[2]) for w in ws]; ends.append((ends[-1][1] + 45 * k, 0))
                for (_, e), (s, _) in zip(ends, ends[1:]):
                    if s - e > 10:
                        g = ink[int(y0):int(y1), int(e) + 4:int(s) - 4]
                        gap |= g.size > 0 and int(((g < 150).sum(0) > 0).sum()) >= 9
                ls.append(dict(page=p, col=c, y=y0 / k, x=x, text=' '.join(w[4] for w in ws), gap=gap))
            passes.append(sorted(ls, key=lambda i: (i['y'], i['x'])))
        for i in passes[0]:
            m = [j for j in passes[1] if abs(j['y'] - i['y']) < H * .006]
            i['alt'] = ' // '.join(j['text'] for j in m)
            i['flag'] = [n for n, v in (('khac', not any(norm(j['text']) == norm(i['text']) for j in m)), ('sot-tu', i.pop('gap'))) if v]
            y, x = int(i['y']), int(i['x'] + .03 * W); b = gray[y:y + int(H * .01), x:x + int(.105 * W)]
            i['dark'] = float(np.percentile(b, 6)) if b.size else 0
        for j in passes[1]:
            if re.search('[A-Za-z]{2}', j['text']) and not any(abs(j['y'] - i['y']) < H * .006 for i in passes[0]):
                passes[0].append(dict(page=p, col=c, y=j['y'], x=j['x'], text='', alt=j['text'], flag=['sot-dong'], dark=0))
        for i in passes[0]: i['W'], i['H'] = W, H
        res += sorted(passes[0], key=lambda i: (i['y'], i['x']))
    return res

def work(t): return asyncio.run(one_page(*t))
if __name__ == '__main__':
    a = argparse.ArgumentParser(); a.add_argument('pdf'); a.add_argument('out'); a.add_argument('--pages', required=True)
    a.add_argument('--cols', type=int, default=2, choices=(1, 2)); a = a.parse_args(); os.makedirs(a.out + '/pages', exist_ok=True)
    with Pool(3) as pool: R = pool.map(work, [(a.pdf, a.out, p, a.cols) for p in parse_pages(a.pages)], chunksize=2)
    L = [l for r in R for l in r]; json.dump(L, open(a.out + '/ocr.json', 'w', encoding='utf8'), ensure_ascii=False, indent=0)
    print(len(L), 'dong,', sum(bool(l['flag']) for l in L), 'dong can soi ->', a.out + '/ocr.json')
~~~~

## scripts/parse_part12.py

<!-- FILE: scripts/parse_part12.py -->
~~~~python
"""Ghep dong OCR thanh cau hoi Part 1 + Part 2, suy dap an tu do dam chu.
  python parse_part12.py OUT --start 208 --pages-per-test 3 --tests 15 [--p1 10 --p2 30] [--key light|dark|none]
Ghi OUT/draft.json; in BAD khi mot cau khong du phuong an.
"""
import argparse, json, re
import common  # stdout utf-8
a = argparse.ArgumentParser(); a.add_argument('out'); a.add_argument('--start', type=int, required=True)
a.add_argument('--pages-per-test', type=int, required=True); a.add_argument('--tests', type=int, required=True)
a.add_argument('--p1', type=int, default=10); a.add_argument('--p2', type=int, default=30)
a.add_argument('--key', default='light', choices=('light', 'dark', 'none')); a = a.parse_args()
FIX = [(r'omcial', 'official'), (r'omce', 'office'), (r'tramc|traffc', 'traffic'), (r'\b([Dd])iffcult', r'\1ifficult'),
       (r"\b([Oo])ffc(e|es|er|ers|ial|ials)\b", r'\1ffic\2'), (r"\b0'clock", "o'clock"), (r'\bofa ', 'of a '),
       (r'\bof(the|them|my|your|our|these|those)\b', r'of \1'), (r'\bIfthe\b', 'If the'), (r'\b(\d+) (st|nd|rd|th)\.', r'\1\2.'),
       (r"(?<![\w$.:-])1(?= (?!o'clock)[a-z]|'(?:m|ll|ve|d)\b)", 'I'), (r'\s+', ' ')]
def fix(t):
    t = t.replace('’', "'").replace('‘', "'").replace('“', '"').replace('”', '"')
    for p, r in FIX: t = re.sub(p, r, t)
    return t.strip()
L = json.load(open(a.out + '/ocr.json', encoding='utf8')); T = {}; bad = 0
for t in range(1, a.tests + 1):
    lo = a.start + (t - 1) * a.pages_per_test; its = []; cur = None; prev = None
    for l in L:
        if not lo <= l['page'] < lo + a.pages_per_test or not l['text']: continue
        s = l['text']; k = (l['page'], l['col'])
        if re.match(r'(Actual )?TEST ?\d*$|Part ?[12I]$', s, re.I): continue
        gap = (l['y'] - prev[1]) / l['H'] if prev and prev[0] == k else 9
        m = re.match(r'^[\(\[{]?\s?([A-D])\s?[\)\]}]\s*(.*)', s)
        if m:
            if m[1] == 'A' and (cur is None or cur['o']): cur = {'q': '', 'o': []}; its.append(cur)
            if cur is None: cur = {'q': '', 'o': []}; its.append(cur)
            cur['o'].append([m[1], m[2], l['dark']])
        elif len(s) <= 6 and re.search(r'\d', s) and not re.search('[a-z]{2}', s): continue   # o so cau
        elif gap < .0215 and cur:                                                              # dong noi tiep
            if cur['o']: cur['o'][-1][1] += ' ' + s
            else: cur['q'] += ' ' + s
        else: cur = {'q': s, 'o': []}; its.append(cur)
        prev = (k, l['y'])
    out = []
    print(f'TEST {t}: {len(its)} cau')
    if len(its) != a.p1 + a.p2: bad += 1; print('  BAD: sai so cau')
    for n, i in enumerate(its, 1):
        q = fix(re.sub(r'^\W*[A-Za-z]{0,2}\d\S{0,3}\s+(?=\S)', '', i['q'])); o = {}
        for x, s, _ in i['o']: o[x] = fix(s)
        v = sorted(((d, x) for x, _, d in i['o']), reverse=a.key == 'light')
        key = v[0][1] if v and a.key != 'none' else '?'
        if a.key != 'none' and len(v) > 1 and abs(v[0][0] - v[1][0]) < 25: print(f'  ? dap an cau {n} khong ro:', v)
        if ''.join(x for x, *_ in i['o']) != ('ABCD' if n <= a.p1 else 'ABC') or bool(q) != (n > a.p1): bad += 1; print(f'  BAD cau {n}:', q, o)
        out.append({'q': q, **o, 'key': key})
    T[t] = out
json.dump(dict(p1=a.p1, p2=a.p2, tests=T), open(a.out + '/draft.json', 'w', encoding='utf8'), ensure_ascii=False, indent=1)
print('BAD:', bad, '->', a.out + '/draft.json')
~~~~

## scripts/review.py

<!-- FILE: scripts/review.py -->
~~~~python
"""Cat anh goc cua moi dong nghi sai, ghep 100 dong/anh de soi bang mat.
  python review.py OUT      (doc OUT/ocr.json, ghi OUT/review_N.png va OUT/review.txt)
"""
import json, re, sys
from PIL import Image, ImageDraw
import common  # stdout utf-8
o = sys.argv[1]
SUS = re.compile(r"omce|omcial|tramc|tr?affc|�|[a-z]\.[a-z]|\$\d*\W*\(|\b[IJ]nan\b|\bIn[eiuo]\w*\b(?<!In)|\b\w*nn[aeiou]?[kr]\w*|[A-Za-z]\d[a-z]|\bofa\b|\bits (?:not|a|an|the|been|in|on)\b|\bI o'clock|0'clock", re.I)
L = [l for l in json.load(open(o + '/ocr.json', encoding='utf8'))
     if (l['flag'] or SUS.search(l['text'])) and re.search('[A-Za-z]{2}', l['text'] + l['alt'])]
cells = []; cache = {}
with open(o + '/review.txt', 'w', encoding='utf8') as f:
    for n, l in enumerate(L):
        f.write(f"{n}\tp{l['page']}.{l['col']}\t{l['text'] or '(sot) ' + l['alt']}\n")
        im = cache.setdefault(l['page'], Image.open(f"{o}/pages/p{l['page']:03}.png")); W = l['W']
        k = 1000 / W; x = int(max(0, l['x'] - .06 * W)); h = .019 * l['H']
        c = im.crop((x, int(l['y'] - .0045 * l['H']), int(x + .53 * W), int(l['y'] - .0045 * l['H'] + h))).resize((530, int(h * k)))
        q = Image.new('L', (570, 30), 255); q.paste(c, (40, 0)); ImageDraw.Draw(q).text((2, 8), str(n), fill=0); cells.append(q)
for s in range(0, len(cells), 100):
    g = cells[s:s + 100]; S = Image.new('L', (1140, 30 * -(-len(g) // 2)), 255)
    for i, c in enumerate(g): S.paste(c, (i % 2 * 570, i // 2 * 30))
    S.save(f'{o}/review_{s // 100}.png'); print(f'{o}/review_{s // 100}.png')
print(len(cells), 'dong; chu OCR tuong ung trong', o + '/review.txt')
~~~~

## scripts/sheet.py

<!-- FILE: scripts/sheet.py -->
~~~~python
"""Ghep nhieu trang thanh anh lon de xem nhanh.
  python sheet.py sach.pdf OUT                           -> toan bo sach, 40 trang/anh
  python sheet.py sach.pdf OUT --pages 36,48,60 --cols 3 --width 500 --crop 0,0.05,0.5,0.75
"""
import argparse, os, pymupdf
from PIL import Image, ImageDraw
from common import parse_pages, page_gray
a = argparse.ArgumentParser(); a.add_argument('pdf'); a.add_argument('out'); a.add_argument('--pages')
a.add_argument('--cols', type=int, default=10); a.add_argument('--rows', type=int, default=4)
a.add_argument('--width', type=int, default=190); a.add_argument('--crop', default='0,0,1,1'); a.add_argument('--name', default='sheet')
a = a.parse_args(); os.makedirs(a.out, exist_ok=True)
d = pymupdf.open(a.pdf); pages = parse_pages(a.pages) if a.pages else list(range(1, len(d) + 1))
l, t, r, b = map(float, a.crop.split(',')); n = a.cols * a.rows
print('so trang:', len(d), '| co lop chu:', any(len(d[i].get_text().strip()) > 50 for i in range(min(len(d), 30))))
for s in range(0, len(pages), n):
    cells = []
    for p in pages[s:s + n]:
        im = page_gray(d, p); w, h = im.size; im = im.crop((int(w*l), int(h*t), int(w*r), int(h*b)))
        im = im.resize((a.width, int(im.height * a.width / im.width))); ImageDraw.Draw(im).text((3, 3), str(p), fill=0); cells.append(im)
    H = max(c.height for c in cells) + 4; rows = -(-len(cells) // a.cols)
    W = Image.new('L', (a.cols * (a.width + 4), rows * H), 255)
    for i, c in enumerate(cells): W.paste(c, (i % a.cols * (a.width + 4), i // a.cols * H))
    f = f'{a.out}/{a.name}_{pages[s]:03}.png'; W.save(f); print(f)
~~~~
