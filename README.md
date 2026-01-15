构建实现深度学习目标检测中的_基于Yolov11的目标检测系统+pyqt5，数据库为sqlite3
@[toc]
基于Yolov11的目标检测系统
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/594cdccfe63d4a28983dcd506f6fa6ab.png)

构建一个带有登录界面的基于YOLO的目标检测系统，涉及到多个方面的工作：用户认证、数据库管理、模型加载与推理、以及图形用户界面（GUI）的开发。以下是一个详细的指南，帮助同学你呀实现这样一个系统。![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/b3d80abd634646aca5131dca3bb9096c.png)


### 1. 环境配置

首先，确保你的环境中安装了必要的库：

```bash
pip install ultralytics opencv-python PyQt5 sqlite3
```
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/74e64f713a38480fb6f8087a291fb41c.png)

### 2. 数据库设计

我们将使用SQLite来存储用户信息。创建一个名为`users.db`的数据库，并在其中创建一个`users`表：

```python
import sqlite3

def setup_db():
    conn = sqlite3.connect('users.db')
    c = conn.cursor()
    c.execute('''CREATE TABLE IF NOT EXISTS users 
                 (id INTEGER PRIMARY KEY AUTOINCREMENT, 
                  username TEXT UNIQUE NOT NULL, 
                  password TEXT NOT NULL)''')
    conn.commit()
    conn.close()

setup_db()
```

### 3. 登录和注册功能

接下来，我们为系统添加登录和注册功能。这将通过PyQt5实现一个简单的登录界面。

#### 登录窗口

```python
from PyQt5.QtWidgets import QApplication, QWidget, QVBoxLayout, QLabel, QLineEdit, QPushButton, QMessageBox
import sys
import sqlite3

class LoginWindow(QWidget):
    def __init__(self):
        super().__init__()
        self.setWindowTitle('Login')
        layout = QVBoxLayout()
        
        self.username_input = QLineEdit(self)
        self.username_input.setPlaceholderText("Username")
        layout.addWidget(self.username_input)

        self.password_input = QLineEdit(self)
        self.password_input.setPlaceholderText("Password")
        self.password_input.setEchoMode(QLineEdit.Password)
        layout.addWidget(self.password_input)

        login_button = QPushButton('Login', self)
        login_button.clicked.connect(self.handle_login)
        layout.addWidget(login_button)

        register_button = QPushButton('Register', self)
        register_button.clicked.connect(self.handle_register)
        layout.addWidget(register_button)

        self.setLayout(layout)

    def handle_login(self):
        username = self.username_input.text()
        password = self.password_input.text()
        if self.authenticate(username, password):
            self.accept()
        else:
            QMessageBox.warning(self, 'Error', 'Bad user or password')

    def authenticate(self, username, password):
        conn = sqlite3.connect('users.db')
        c = conn.cursor()
        c.execute("SELECT * FROM users WHERE username=? AND password=?", (username, password))
        result = c.fetchone()
        conn.close()
        return result is not None

    def handle_register(self):
        username = self.username_input.text()
        password = self.password_input.text()
        if username and password:
            conn = sqlite3.connect('users.db')
            c = conn.cursor()
            try:
                c.execute("INSERT INTO users (username, password) VALUES (?, ?)", (username, password))
                conn.commit()
                QMessageBox.information(self, 'Success', 'User registered successfully!')
            except sqlite3.IntegrityError:
                QMessageBox.warning(self, 'Error', 'Username already exists.')
            finally:
                conn.close()

if __name__ == '__main__':
    app = QApplication(sys.argv)
    window = LoginWindow()
    window.show()
    sys.exit(app.exec_())
```

### 4. 目标检测界面

一旦用户成功登录，我们可以显示目标检测界面。这里，我们将使用YOLOv8作为示例（因为截至我最后更新的信息，YOLOv11并不存在，但你可以根据实际版本替换）。

#### 检测窗口

```python
from PyQt5.QtWidgets import QMainWindow, QVBoxLayout, QWidget, QLabel, QPushButton
from PyQt5.QtGui import QImage, QPixmap
import cv2
from ultralytics import YOLO
import sys

class DetectionWindow(QMainWindow):
    def __init__(self):
        super().__init__()
        self.setWindowTitle('Object Detection')
        self.setGeometry(100, 100, 800, 600)
        self.model = YOLO('yolov8n.pt')  # 或者选择其他变体如'yolov8s.pt', 'yolov8m.pt'等
        
        self.image_label = QLabel(self)
        layout = QVBoxLayout()
        layout.addWidget(self.image_label)
        
        button_layout = QVBoxLayout()
        detect_image_button = QPushButton('Detect Image', self)
        detect_image_button.clicked.connect(self.detect_image)
        button_layout.addWidget(detect_image_button)
        
        central_widget = QWidget()
        central_widget.setLayout(layout)
        self.setCentralWidget(central_widget)
    
    def detect_image(self):
        img_path = "path/to/your/image.jpg"  # 更改为实际路径
        results = self.model.predict(img_path, conf=0.5)
        for result in results:
            for box in result.boxes:
                cls, conf = box.cls.item(), box.conf.item()
                label = self.model.model.names[int(cls)]
                print(f"Detected {label} with confidence {conf:.2f}")
        self.display_image(img_path)
    
    def display_image(self, img_path):
        image = cv2.imread(img_path)
        rgb_image = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)
        h, w, ch = rgb_image.shape
        bytes_per_line = ch * w
        convert_to_Qt_format = QImage(rgb_image.data, w, h, bytes_per_line, QImage.Format_RGB888)
        p = convert_to_Qt_format.scaled(800, 600, aspectRatioMode=1)
        self.image_label.setPixmap(QPixmap.fromImage(p))

if __name__ == "__main__":
    app = QApplication(sys.argv)
    window = DetectionWindow()
    window.show()
    sys.exit(app.exec_())
```

### 5. 连接登录和检测窗口

为了让登录成功后跳转到检测窗口，我们需要修改登录窗口的`handle_login`方法：

```python
def handle_login(self):
    username = self.username_input.text()
    password = self.password_input.text()
    if self.authenticate(username, password):
        self.detection_window = DetectionWindow()
        self.detection_window.show()
        self.close()
    else:
        QMessageBox.warning(self, 'Error', 'Bad user or password')
```

那么同学呀


以上步骤提供了一个基本框架，具体实现可能需要根据实际情况做出调整。希望这个指南对你有所帮助！

文章及代码仅供参考。
