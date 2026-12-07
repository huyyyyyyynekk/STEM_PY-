Phantom_Landmarks/
├── dataset/                    # Thư mục ảnh mẫu của 36 ký hiệu (0–9, A–Z) phục vụ bảng tra cứu Web
│   ├── 0/ ... 9/               # Ảnh mẫu các chữ số từ 0 đến 9
│   └── a/ ... z/               # Ảnh mẫu các chữ cái từ A đến Z
├── hand_landmarks.npz          # Tập dữ liệu tọa độ chuẩn hóa của 36 ký tự 1 tay (63D -> mở rộng 129D)
├── custom_2hands.npz           # Tập dữ liệu tọa độ 129D của các từ vựng 2 tay thu thập bổ sung
├── asl_landmarks_model.pkl     # Tệp đóng gói mô hình đã huấn luyện (Scaler + PCA + SVM + Siêu tham số)
├── collect_2hands.py           # Công cụ thu thập và gán nhãn dữ liệu cử chỉ 2 tay qua webcam
├── train_landmarks.py          # Mô-đun hợp nhất dữ liệu, tăng cường hình học và huấn luyện mô hình
└── app_landmarks.py            # Máy chủ Flask-SocketIO suy luận thời gian thực và giao diện Web
