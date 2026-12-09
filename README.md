# Phân cụm dữ liệu với Hierarchical Clustering & K-Means

> **Lưu ý:** Toàn bộ các bài thực hành trong repository này sử dụng **dữ liệu mẫu tự sinh (synthetic data)** mô phỏng các kịch bản thực tế (khách hàng, sinh viên, kinh tế - xã hội, sản phẩm, văn bản, hình ảnh) kết hợp với bộ dữ liệu **Iris** có sẵn trong thư viện `scikit-learn`.

Repository tổng hợp các bài thực hành về thuật toán phân cụm học không giám sát (**Unsupervised Clustering**), tập trung vào **Hierarchical Clustering** (phân cụm phân cấp tăng dần, dendrogram, `fcluster`) và **K-Means** (phương pháp Elbow tìm số cụm tối ưu, tâm cụm, trực quan hóa).

## Cấu trúc thư mục

```text
.
├── README.md
└── notebook.ipynb
```

## Nội dung thực hành (`notebook.ipynb`)

### Phần 1: Phân cụm cơ bản & Trực quan hóa
1. **Phân cụm khách hàng (Hierarchical Clustering):** Phân nhóm dựa trên độ tuổi, thu nhập hàng năm và điểm tín dụng; trực quan hóa cây phân cấp (dendrogram).
2. **Phân cụm sinh viên theo điểm số (Hierarchical Clustering):** Gom nhóm kết quả học tập tương đồng qua 4 môn (Toán, Lý, Hóa, Sinh).
3. **Phân cụm các thành phố (Hierarchical Clustering):** Đánh giá đặc điểm kinh tế - xã hội dựa trên GDP bình quân đầu người, mức sống, tỷ lệ thất nghiệp và giáo dục.
4. **Phân cụm khách hàng (K-Means & Elbow):** Phân cụm theo độ tuổi và chi tiêu; sử dụng biểu đồ Elbow (SSE / Inertia) để xác định số cụm $K$ tối ưu.
5. **Phân cụm sản phẩm theo phản hồi (K-Means):** Phân nhóm đánh giá chất lượng, giá cả, mẫu mã, độ bền và đề xuất hướng cải tiến cho từng nhóm.

### Phần 2: Bài toán mở rộng
1. **Phân tích hành vi tiếp thị khách hàng (Hierarchical Clustering):** Xử lý dữ liệu hỗn hợp (tần suất mua hàng, chi tiêu trung bình, loại sản phẩm yêu thích) bằng One-Hot Encoding và chuẩn hóa dữ liệu.
2. **Phân cụm văn bản (Hierarchical + TF-IDF):** Biểu diễn văn bản thành vector số với `TfidfVectorizer` và gom nhóm theo chủ đề.
3. **Phân cụm dữ liệu hình ảnh (Hierarchical Clustering):** Trích xuất đặc trưng số từ ảnh (trung bình kênh màu RGB, độ sắc nét) để phân cụm.
4. **Phân cụm bộ dữ liệu Iris (K-Means):** Áp dụng K-Means trên tập `load_iris()`, đối chiếu với nhãn loài thực tế (Accuracy, Adjusted Rand Index) và trực quan hóa so sánh.

## Công nghệ & Thư viện sử dụng

* **Ngôn ngữ:** Python 3
* **Thư viện:** `numpy`, `pandas`, `matplotlib`, `scikit-learn`, `scipy`

## Hướng dẫn chạy code

* **Cách 1 (Google Colab):** Mở trực tiếp file `notebook.ipynb` trên Google Colab và chạy lần lượt các cell (`Runtime -> Run all`).
* **Cách 2 (Local):** Cài đặt các thư viện cần thiết và mở bằng Jupyter Notebook / VS Code:
  ```bash
  pip install numpy pandas matplotlib scikit-learn scipy
  ```
