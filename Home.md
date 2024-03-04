Pyside2를 사용하여 버튼을 만들고 그 버튼의 배경색을 이쁜 녹색으로 설정하는 간단한 예제 코드를 제공해 드리겠습니다. 이 예제에서는 QtWidgets을 사용하여 기본적인 윈도우 창과 버튼을 만들고, 스타일 시트를 사용하여 버튼의 배경색을 지정합니다.

```python
from PySide2.QtWidgets import QApplication, QWidget, QPushButton, QVBoxLayout
from PySide2.QtGui import QColor

class MyWindow(QWidget):
    def __init__(self):
        super().__init__()

        # 버튼 생성
        self.button = QPushButton("Click me!")

        # 버튼 스타일 시트를 사용하여 배경색 지정
        self.button.setStyleSheet("background-color: #4CAF50; color: white; border: none; padding: 10px;")

        # 버튼 클릭 이벤트 연결
        self.button.clicked.connect(self.on_button_click)

        # 레이아웃 생성
        layout = QVBoxLayout(self)
        layout.addWidget(self.button)

        # 윈도우 설정
        self.setWindowTitle("Colored Button Example")
        self.setGeometry(300, 300, 300, 100)

    def on_button_click(self):
        print("Button clicked!")

if __name__ == "__main__":
    app = QApplication([])
    window = MyWindow()
    window.show()
    app.exec_()
```

이 코드는 PySide2를 사용하여 간단한 GUI 창을 만들고, 그 안에 녹색으로 스타일링된 버튼을 추가합니다. `self.button.setStyleSheet("background-color: #4CAF50; color: white; border: none; padding: 10px;")` 부분에서 배경색을 변경할 수 있습니다. 여기서 사용된 `#4CAF50`은 녹색을 나타내는 색상 코드입니다. 이 코드를 실행하면 녹색 배경의 버튼이 포함된 윈도우가 나타날 것입니다.