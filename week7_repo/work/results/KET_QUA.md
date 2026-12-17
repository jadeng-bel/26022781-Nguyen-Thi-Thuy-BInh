# Kết quả chạy – UET.AI2010 Buổi 8

Chạy từ thư mục gốc: `python code/<tên>.py` (Python 3, scikit-learn 1.9.1). Output thô nằm trong `results/*.txt`.

| # | Script | Kết quả chính |
|---|--------|---------------|
| 01 | Hồi quy tuyến tính | Hệ số [0.88, -0.27], chặn 1.6; RMSE 0.71; R² 0.897; dự đoán (6 giờ, vắng 1) = 6.6 |
| 02 | Gradient descent | MSE 30.05 → 0.652; w = 0.873, b = 0.915 |
| 03 | Logistic | Accuracy 0.867; P(đậu) = 0.004 / 0.023 / 0.131 / 0.492 / 0.976 cho 1/2/3/4/6 giờ |
| 04 | k-NN (tự cài) | Accuracy (k=5) = 0.978 |
| 05 | Cây quyết định | Accuracy 0.933 (độ sâu 3, luật NẾU–THÌ trong file txt) |
| 06 | K-means (tự cài) | 8 vòng lặp; tâm (29.0, 73.5), (60.3, 49.0), (88.3, 24.9); cỡ cụm 50/60/40 |
| 07 | Q-learning | Chính sách trên lưới 4x4 (xem file txt), tránh bẫy X, tới đích G |
| 08 | Perceptron | AND 1.00, OR 1.00, XOR 0.50 (không tách tuyến tính) |
| 09 | Forward/backward | p = 0.542, L = 0.21; dL/dW2 = [-0.147, -0.152] |
| 10 | MLP tự cài (XOR) | Loss 0.2749 → 0.0006; dự đoán [0.02, 0.98, 0.98, 0.03] |
| 11 | Moons | Test: Logistic 0.908, k-NN 0.950, Cây 0.908, MLP 0.942 |
| 12 | Digits | Train 1.0, Test 0.976 |
| 13 | Tích chập Sobel | Ảnh 8x8 → bản đồ đặc trưng 6x6 |
| 14 | Điều chuẩn | Test: không điều chuẩn 0.850, weight decay 0.858, early stopping 0.800 |
