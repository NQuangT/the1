# Cài đặt các gói cần thiết
pip install "numpy<2"
pip install opencv-python==4.9.0.80
pip install mediapipe==0.10.21

# Tạo môi trường ảo
 python -m venv .venv_xuong 
 # Kích hoạt môi trường ảo
.venv_xuong\Scripts\Activate.ps1
# cài 
python -m pip install -r requirements.txt