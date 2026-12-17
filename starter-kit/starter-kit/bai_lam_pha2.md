# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:** Bùi Trung Kiên
- **Lớp:** HN-KS25-CNTT2
- **Link repository:** https://github.com/kbui07/HN-K25-CNTT2_CTDL_GT_H01
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Claude
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://claude.ai/share/9aee5a2a-ced7-4478-97f5-fb18a80d0967

## 4.6. Khách tiêm rời hàng chờ

> Chấm trực tiếp trên file vaxpoint/hang_doi.py (phương thức roi_hang).

- [ ] roi_hang

## 4.7. Kiểm thử roi_hang với pytest

> Hai hàm test chấm trực tiếp trên file vaxpoint/test_roi_hang.py.

### Kết quả chạy python -m pytest -q test_roi_hang.py

```text
PS C:\Users\Trung Kien\Downloads\starter-kit\starter-kit\vaxpoint> python -m pytest -q test_roi_hang.py
..                                                                                                                                                                                                                                    [100%]
============================================================================================================= warnings summary =============================================================================================================
..\..\..\..\AppData\Local\Programs\Python\Python314\Lib\site-packages\anyio\pytest_plugin.py:14
  C:\Users\Trung Kien\AppData\Local\Programs\Python\Python314\Lib\site-packages\anyio\pytest_plugin.py:14: PytestRemovedIn10Warning: _pytest.python.CallSpec2 has been renamed to CallSpec.
  The CallSpec2 alias will be removed in pytest 10.
  Update imports to use CallSpec instead.
  See https://docs.pytest.org/en/stable/deprecations.html#callspec2-renamed
    from _pytest.python import CallSpec2

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
2 passed, 1 warning in 0.03s

```

## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy python kiem_chung.py

```text
PS C:\Users\Trung Kien\Downloads\starter-kit\starter-kit\vaxpoint> python kiem_chung.py
TH1. Hàng rỗng, gọi roi_hang("VX-111")
   roi_hang trả False; to_list() = []; size() = 0; head is None: True; tail is None: True
TH2. Hàng chỉ có VX-111, khách tiêm đó rời hàng
   roi_hang trả True; to_list() = []; size() = 0; head is None: True; tail is None: True
TH3. Hàng VX-111, VX-222, VX-333; khách tiêm cuối rời hàng, sau đó thêm VX-444
   roi_hang trả True; to_list() = ['VX-111', 'VX-222']; size() = 2; head is None: False; tail is None: False
   Sau khi thêm VX-444: to_list() = ['VX-111', 'VX-222', 'VX-444']; size() = 3; head is None: False; tail is None: False
TH4. Hàng VX-111, VX-222; gọi roi_hang("VX-999") (không có trong hàng)
   roi_hang trả False; to_list() = ['VX-111', 'VX-222']; size() = 2; head is None: False; tail is None: False
PS C:\Users\Trung Kien\Downloads\starter-kit\starter-kit\vaxpoint> 

```

| Trường hợp | Đúng/Sai so với Mục 4.6 | Nếu Sai: chỗ sai |
|---|---|---|
| TH1. Hàng rỗng | Đúng | – |
| TH2. Hàng chỉ có 1 khách tiêm, khách tiêm đó rời hàng | Đúng | – |
| TH3. Khách tiêm cuối rời hàng, sau đó thêm 1 khách tiêm mới | Đúng | – |
| TH4. Mã tiêm chủng không có trong hàng | Đúng | – |

### b) Độ phức tạp của roi_hang

| Bước | Độ phức tạp (xấu nhất) | Lý do (một câu) |
|---|---|---|
| Tìm node có giá trị value | O(n) | Phải duyệt từng node từ đầu hàng, xấu nhất là giá trị nằm ở cuối hoặc không có. |
| Gỡ node khỏi hàng (đã biết node đó và node đứng trước) | O(1) | Chỉ cần gán lại một vài con trỏ (next, head, tail) và giảm size. |

Đổi sang danh sách liên kết đôi, độ phức tạp của cả roi_hang có giảm không? Vì sao?

Không giảm, vẫn là O(n). Danh sách liên kết đôi chỉ giúp gỡ node không cần giữ node đứng trước, mà bước gỡ vốn đã O(1), còn bước tìm node theo giá trị vẫn phải duyệt O(n) nên quyết định độ phức tạp của cả hàm.
