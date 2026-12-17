# Week 7 · Giới thiệu Trí tuệ nhân tạo

**UET.AI2010 – Trường Đại học Công nghệ, ĐHQGHN**

**Sinh viên** Phạm Minh Tâm  
**Mã sinh viên** 26023007  
**Lớp** AI4

[Đọc notebook đã chạy](Week_7.ipynb) · [Xem báo cáo PDF](Bao_cao_Week_7.pdf)

Bài thực hành gồm 14 chương trình Python và phần thảo luận trang 83. Các ví dụ dùng luật, học có giám sát, phân cụm, học tăng cường và mạng nơ-ron. Trên cùng 45 hoa Iris, k-NN dự đoán đúng 44 mẫu, còn mạng nhiều lớp (MLP) đúng 43 mẫu.

## Nội dung dự án

| Tệp hoặc thư mục | Nội dung |
|---|---|
| [code/](code/) | 14 tệp Python gốc của giảng viên, đánh số từ 01 đến 14 |
| [data/](data/) | [Điểm thi](data/diem_thi.csv) (60 dòng), [Iris](data/iris.csv) (150 dòng) và [khách hàng](data/khach_hang.csv) (150 dòng) |
| [gen_data.py](gen_data.py) | Tệp tạo lại dữ liệu của giảng viên. Chạy tệp này sẽ ghi đè ba CSV. Dự án đã có đủ dữ liệu. |
| [Week_7.ipynb](Week_7.ipynb) | Mã nguồn, kết quả, hình minh họa và thảo luận |
| [Bao_cao_Week_7.pdf](Bao_cao_Week_7.pdf) | Báo cáo ngắn về kết quả thực hành |
| [Bao_cao_Week_7.docx](Bao_cao_Week_7.docx) | Bản Word của báo cáo thực hành |
| [requirements.txt](requirements.txt) | Các thư viện Python dùng để chạy dự án |
| [.gitignore](.gitignore) | Các tệp tạm và môi trường ảo cần bỏ qua khi dùng Git |

Tên bài theo Portal là **Week 7**. Trang bìa tài liệu và `README.txt` trong gói gốc ghi “Buổi 8”. Số trang dưới đây tính theo tệp PDF gồm 85 trang, kể cả bìa. Bài 01 và 02 giữ thứ tự tên tệp dù trang mã nguồn trong slide lần lượt là 22 và 21.

## Chạy trên MacBook

Có thể xem ngay mã và kết quả bằng cách mở notebook trên GitHub. Để chạy lại trên máy, tải và giải nén **cả dự án**. Dùng Python 3.12 như môi trường thử nghiệm. Trong Terminal, chuyển đến thư mục có `code/`, `data/` và notebook. Ví dụ, nếu giải nén trong Downloads và thư mục tên là `AI-Week-7_Pham_Minh_Tam_26023007_AI4`, chạy các lệnh sau.

```bash
cd ~/Downloads/AI-Week-7_Pham_Minh_Tam_26023007_AI4
python3 --version
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Nếu tên thư mục khác, có thể gõ `cd ` (có dấu cách) rồi kéo thư mục từ Finder vào Terminal và nhấn Enter. Nếu máy cài nhiều phiên bản Python, có thể thay `python3` bằng `python3.12` khi tạo môi trường.

### Chạy một chương trình

Giữ Terminal ở thư mục gốc. Mỗi chương trình tự đọc đường dẫn tương đối như `data/diem_thi.csv`.

```bash
python code/01_linreg.py
```

### Chạy lần lượt cả 14 chương trình

```bash
for file in code/*.py; do
    echo "$file"
    python "$file" || break
done
```

### Chạy notebook

```bash
python -m jupyterlab
```

Mở `Week_7.ipynb` trong JupyterLab. Chọn **Kernel → Restart Kernel and Run All Cells** rồi lưu bằng **⌘S** khi các ô đã chạy xong. Khi mở Terminal lần sau, trở về thư mục dự án và chạy lại `source .venv/bin/activate`.

## Kết quả thực hành

Các tỉ lệ phần trăm được tính từ số dự đoán đúng trước khi làm tròn. Với những bài có tập kiểm tra, bảng ghi kết quả trên tập đó trừ khi có chú thích riêng.

| Bài | Trang mã | Kết quả |
|---|---:|---|
| [01. Hồi quy tuyến tính](code/01_linreg.py) | 22 | RMSE 0,71 điểm, R² 0,897. Học 6 giờ và vắng 1 buổi cho dự đoán 6,60 điểm. |
| [02. Hạ gradient](code/02_gradient_descent.py) | 21 | MSE giảm từ 30,053 xuống 0,652. Hệ số 0,873 và độ lệch 0,915. |
| [03. Logistic](code/03_logistic.py) | 25 | Đúng 13/15 mẫu (86,67%). Xác suất đậu ước tính khi học 6 giờ là 97,6%. |
| [04. k-NN tự cài đặt](code/04_knn_scratch.py) | 28 | k = 5, đúng 44/45 hoa (97,78%). |
| [05. Cây quyết định](code/05_tree.py) | 31–32 | Độ sâu tối đa 3, đúng 42/45 hoa (93,33%). |
| [06. k-means](code/06_kmeans_scratch.py) | 35 | Hội tụ sau 8 vòng. Ba nhóm có 50, 60 và 40 khách hàng. |
| [07. Q-learning](code/07_qlearning.py) | 38–39 | Từ góc trên bên trái, đi xuống 3 bước rồi sang phải 3 bước để đến đích. |
| [08. Perceptron](code/08_perceptron.py) | 47 | AND và OR đúng 100%, XOR đúng 50% trên bảng chân trị. |
| [09. Lan truyền tới và ngược](code/09_forward_backward.py) | 55 | Dự đoán 0,542 và mất mát 0,210. |
| [10. MLP tự cài đặt](code/10_mlp_scratch.py) | 58 | Mất mát cuối 0,0006. Đúng 4/4 trường hợp XOR với ngưỡng 0,5. |
| [11. Hai nửa vầng trăng](code/11_moons.py) | 63 | k-NN 95,00%, MLP 94,17%, logistic và cây cùng đạt 90,83%. |
| [12. Nhận dạng chữ số](code/12_digits.py) | 66 | MLP đúng 439/450 ảnh (97,56%). |
| [13. Tích chập](code/13_conv.py) | 69 | Bộ lọc Sobel 3 × 3 chuyển ảnh 8 × 8 thành bản đồ đặc trưng 6 × 6. |
| [14. Điều chuẩn](code/14_regularization.py) | 73 | Không điều chuẩn 85,00%, L2 85,83%, dừng sớm 80,00%. |

## Hoạt động Iris trang 83

Cả hai mô hình dùng cùng cách chia 105 mẫu huấn luyện và 45 mẫu kiểm tra (`random_state=42`, `stratify=y`). Tệp CSV trùng với `load_iris()` về bốn số đo, nhãn và thứ tự mẫu. k-NN dùng số đo ban đầu như trang 28. MLP dùng hai lớp ẩn (16, 8) và chuẩn hóa dựa trên tập huấn luyện như trang 62.

k-NN nhầm một hoa *virginica* thành *versicolor*, MLP nhầm hai hoa như vậy. Chênh lệch là **1 mẫu**, tương ứng **2,22 điểm phần trăm**. Kết quả kiểm tra chéo năm phần ở trang 79 được trình bày riêng trong notebook.

## Đối chiếu với tài liệu

- Giữ nguyên 14 chương trình, ba CSV và `gen_data.py` từ gói **Code and Data week 7** của giảng viên. Không chạy lại bộ sinh CSV.
- Các kết quả in ra từ 14 chương trình khớp với slide ở độ chính xác hiển thị. Khác phiên bản thư viện có thể làm số liệu thay đổi nhẹ.
- Notebook bổ sung ví dụ trang 10, 45, 62, 79, 81 và hoạt động trang 83. Biểu đồ, kiểm tra dữ liệu và ví dụ chuẩn hóa trong từng lượt kiểm tra chéo dùng các ô riêng. Các tệp trong `code/` chỉ in kết quả dạng văn bản.
- Đã kiểm tra với Python 3.12, NumPy 2.3.5, pandas 2.2.3, scikit-learn 1.8.0 và Matplotlib 3.10.8. Sau khi khởi động lại kernel, cả 27 ô mã đều chạy thành công và cho cùng kết quả.
