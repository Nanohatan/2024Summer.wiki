# 画像とは
画像とは，視覚情報をデジタルデータ（数値）として表現したものである．

コンピュータ上における画像はピクセルと呼ばれる小さな点の集まりとして保存され，それぞれのピクセルは色や明るさの情報を持っている．

# 画像ファイルの形式
画像は，大きく分けてビットマップ画像（ラスタ画像）とベクター画像の2種類に分類される．

ビットマップ画像はピクセル単位で情報を持ち，JPEGやPNGが一般的である．また，ベクター画像は数式を使って画像を表現し，解像度に依存せずに拡大縮小できる．

代表的な形式はSVGやEPSである．

# 画像処理とは
画像処理（Image processing）とは，画像を入力とし，それに対して何らかの処理を施すことである [1]．

画像処理は，画像の明るさやコントラストを変えるといった**画像自身に処理を施すこと**，もしくは画像に何か**処理を施した後に情報を取り出すこと**の2つに分けられる．特に，後者は**画像解析**と呼ぶ．

今回は前者の画像自身に処理を施した画像処理について学ぶ．使用する画像は[このページからダウンロード](https://github.com/Nanohatan/2024Summer/blob/main/python/image_processing/teddy_bear.png)する（画像サイズ1024x1024, Dall-E3で作成）．

画像に対して処理を施す場合，画像ピクセル毎に処理を実行しなければならない．ピクセルは各行と列の番号を指定することで選択することが出来る．

画像に対する計算処理は (a)2次元座標系で，画像のピクセル選択は (b)画像座標系で指定しなければならないので注意が必要である．

![](https://github.com/Nanohatan/2024Summer/blob/main/python/image_processing/coordinate_system.png)

[Python Image Liblary (PIL, Pillow)](https://pillow.readthedocs.io/en/stable/) を使用して画像処理を行う．pipを使用してインストールする．
```
python3 -m pip install --upgrade pip
python3 -m pip install --upgrade Pillow
```
## 画像ファイルの入力・出力・保存

画像処理を実行するpythonファイル`image_processing.py`を作成する．

pythonファイルを作成したら，ダウンロードした画像ファイル`teddy_bear.png`を読み込んで描画するコードを書く．

_！このとき，ダウンロードした画像と実行するpythonファイルは同じフォルダに入れる．_
```
from PIL import Image

img = Image.open("./teddy_bear.png")
img.show()
```
読み込んだ画像を名前を変更して出力，保存する．

```
img.save("./bear.png", "png")
```
## 画像の情報

読み込んだ画像の情報を確認する．
`format`は画像の形式，`size`は画像サイズ，`mode`は画像のチャンネルを表している．

今回使用している画像は1024x1024のpngファイルなので正しいか確認する．
```
print(img.format, img.size, img.mode) # PNG (1024, 1024) RGBA
```
pngファイルでは**R**ed, **G**reen, **B**lueの3チャンネルに加え，透過度を示す**A**lphaチャンネルが存在する．

そのため，`mode`では`RGBA`として表示される．その他，グレースケール画像ではLuminanceの`L`，カラー画像では`RGB`や`CMYK`が使用される．

※カラー画像にはRGBとCMYKの2種類があり，一般的にコンピュータ上の色表現にはRGB，実際の印刷物の色表現にはCMYKを使用する．[詳しく知りたい方はこちら（外部リンク）](https://www.vistaprint.com/hub/correct-file-formats-rgb-and-cmyk)．

## 画像の切り抜き（クロップ）

画像の範囲`box`を指定してクロップする．右側のような画像が出力されたら正解．

![](https://github.com/Nanohatan/2024Summer/blob/main/python/image_processing/crop.png)
<img src="https://github.com/Nanohatan/2024Summer/blob/main/python/image_processing/cropped.png" width="300">

```
img = Image.open("./bear.png")

box = (100, 200, 500, 400) # (left, upper, right, lower)
region = img.crop(box)

region.show()
```
### ？ boxの指定範囲を変えてクマのぬいぐるみだけの画像を出力してみよう
クロップした画像のファイル名は`cropped_bear`にする．

<img src="https://github.com/Nanohatan/2024Summer/blob/main/python/image_processing/teddy_bear.png" width="300">　ー＞　
<img src="https://github.com/Nanohatan/2024Summer/blob/main/python/image_processing/cropped_bear.png" width="250">

## 画像の色変化
画像の色変化は画像内のピクセルの色を変更する処理である．
色調補正（明るさやコントラストの調整），カラー変換（モノクロ化やセピア調など），色空間変換（RGBからHSVへの変換など）がある．

Pillowでは`ImageEnhance`と呼ばれるモジュールを使用して色変化操作をする．
`ImageEnhance`の`enhance`関数では，画像の鮮やかさ調整ができる（色を強調する）．
`ImageEnhance`モジュールの詳細な説明は[こちら](https://pillow.readthedocs.io/en/stable/reference/ImageEnhance.html)．

各色変化操作に対する`ImageEnhance`オブジェクトを生成した後，`enhance`関数を使用して実行する．

`ImageEnhance`の`Color`オブジェクトを作成して鮮やかさを調整したい場合は次のように行う．

<img src="https://github.com/Nanohatan/2024Summer/blob/main/python/image_processing/cropped_bear.png" width="250">　ー＞　
<img src="https://github.com/Nanohatan/2024Summer/blob/main/python/image_processing/enhance_bear.png" width="250">

```
from PIL import Image, ImageEnhance

img = Image.open("./cropped_bear.png")

# 鮮やかさの調整, Colorオブジェクトを生成
enhance_img = ImageEnhance.Color(img)  
enhance_img = enhance_img.enhance(0.2)

# 調整した画像を確認
enhance_img.show()
```

### ？ クマぬいぐるみ画像を色々調整してみよう
1. コントラストの調整（Contrast）
2. 明るさの調整（Brightness）
3. シャープネスの調整（Sharpness）

<img src="https://github.com/Nanohatan/2024Summer/blob/main/python/image_processing/cropped_bear.png" width="250">　ー＞　
<img src="https://github.com/Nanohatan/2024Summer/blob/main/python/image_processing/sharp_bear.png" width="250">

```
from PIL import Image, ImageEnhance

img = Image.open("./python/image_processing/cropped_bear.png")

# シャープネスの調整, Sharpnessオブジェクトを生成
sharp_img = ImageEnhance.Sharpness(img)  
sharp_img = sharp_img.enhance(5.0)

sharp_img.show()
```


## 画像の2値化
画像を白と黒の2色だけで表現する処理のことを2値化と呼ぶ．

グレースケール画像をしきい値を基準に白黒に変換することで，輪郭抽出や文字認識などの前処理として利用される．

_！2値化を行うときはカラー画像ではなく，グレースケール画像を使用する．_

<img src="https://github.com/Nanohatan/2024Summer/blob/main/python/image_processing/cropped_bear.png" width="250">　ー＞　
<img src="https://github.com/Nanohatan/2024Summer/blob/main/python/image_processing/gray_bear.png" width="250">　ー＞　
<img src="https://github.com/Nanohatan/2024Summer/blob/main/python/image_processing/binary_bear.png" width="250">

```
img = Image.open("./python/image_processing/cropped_bear.png")

# グレースケールに変換
gray_img = img.convert('L')

# 2値化（閾値200を指定）
threshold  = 200
binary_img = gray_img.point(lambda x: 255 if x > threshold else 0, mode='1')

gray_img.show()
binary_img.show()
```

### ？ 閾値`threshold`を`100,150,230`に変えたときの2値画像を出力してみよう


## 画像の回転・拡大・縮小
画像を指定した角度に回転させたり，画像のサイズを変更することで拡大・縮小したりできる．

Pillowにおける画像は`rotate`もしくは`transpose`関数を使用することで回転可能である．詳細はこちら（[rotate](https://pillow.readthedocs.io/en/stable/reference/Image.html#PIL.Image.Image.rotate)，[transpose -1](https://pillow.readthedocs.io/en/stable/reference/Image.html#PIL.Image.Image.rotate)，[transpose -2](https://pillow.readthedocs.io/en/stable/reference/Image.html#PIL.Image.Image.rotate)）．

_！使用する関数によって角度の指定方法が異なるので注意（度数法° or 弧度法rad）_

`rotate`関数では画像の左上を中心とし，指定した角度だけ回転させている．

<img src="https://github.com/Nanohatan/2024Summer/blob/main/python/image_processing/rotate_system.png" width="400">

<img src="https://github.com/Nanohatan/2024Summer/blob/main/python/image_processing/cropped_bear.png" width="250">　ー＞　
<img src="https://github.com/Nanohatan/2024Summer/blob/main/python/image_processing/rotated_bear.png" width="300">

```
img = Image.open("./cropped_bear.png")

# 画像回転
rotated_img = img.transpose(Image.Transpose.ROTATE_90)
# rotated_img = img.rotate(90)

rotated_img.show()
```
### ？ 角度`270°`で回転させたときの画像を出力してみよう

***

# 画像処理アプリの作成
PythonのGUIツール`Tkinter`を使用して，3章で実装した各処理を実行できるような画像処理アプリ（GUI）を作成する．

GUI（Graphical User Interface）とは，視覚的な要素を使ってユーザーとコンピュータの間で操作を行うインターフェースである．
terminalなど，文字で表現されるCUI（Character User Interface）とは異なり，ボタンやスライダーなどを使って直感的に操作できる．

始めに`Tkinter`をインストールする．
```
pip install pytk
```
ちゃんとインストール出来ているかを確認する．成功していればGUIウィンドウが表示される．
```
python -m tkinter
```
ChatGPTで出したコードを参考に直していこう．

```
import tkinter as tk
from tkinter import filedialog, messagebox
from PIL import Image, ImageTk, ImageOps, ImageEnhance

class ImageProcessingApp:
    def __init__(self, root):
        self.root = root
        self.root.title("Image Processing App")
        self.image_path = None
        self.original_image = None
        self.processed_image = None
        
        # GUI elements
        self.canvas = tk.Canvas(root, width=800, height=600)
        self.canvas.pack()
        
        self.button_frame = tk.Frame(root)
        self.button_frame.pack(fill=tk.X)
        
        self.load_button = tk.Button(self.button_frame, text="Load Image", command=self.load_image)
        self.load_button.pack(side=tk.LEFT, padx=5, pady=5)
        
        self.save_button = tk.Button(self.button_frame, text="Save Image", command=self.save_image)
        self.save_button.pack(side=tk.LEFT, padx=5, pady=5)
        
        self.color_button = tk.Button(self.button_frame, text="Color Change", command=self.change_color)
        self.color_button.pack(side=tk.LEFT, padx=5, pady=5)
        
        self.binarize_button = tk.Button(self.button_frame, text="Binarize", command=self.binarize)
        self.binarize_button.pack(side=tk.LEFT, padx=5, pady=5)
        
        self.rotate_button = tk.Button(self.button_frame, text="Rotate", command=self.rotate)
        self.rotate_button.pack(side=tk.LEFT, padx=5, pady=5)
 

    def load_image(self):
        file_path = filedialog.askopenfilename()
        if file_path:
            self.image_path = file_path
            self.original_image = Image.open(file_path)
            self.processed_image = self.original_image.copy()
            self.show_image(self.original_image)

    def save_image(self):
        # 画像保存処理を書こう

    def resize_image(self, image, max_width, max_height):
        original_width, original_height = image.size
        aspect_ratio = original_width / original_height
        
        if original_width > original_height:
            new_width = min(max_width, original_width)
            new_height = int(new_width / aspect_ratio)
        else:
            new_height = min(max_height, original_height)
            new_width = int(new_height * aspect_ratio)
        
        return image.resize((new_width, new_height), Image.Resampling.LANCZOS)

    def show_image(self, img):
        img = self.resize_image(img, 400, 300)
        self.canvas.image = ImageTk.PhotoImage(img)
        self.canvas.create_image(400, 300, image=self.canvas.image, anchor=tk.CENTER)
        
    def change_color(self):
        # 色調整処理を書こう
            
    def binarize(self):
        # 2値化処理を書こう
    
    def rotate(self):
        # 回転処理を書こう

if __name__ == "__main__":
    root = tk.Tk()
    app = ImageProcessingApp(root)
    root.mainloop()

```

# 参考文献
[1] ディジタル画像処理編集委員会（2020），ディジタル画像処理［改訂第二版］，公益財団法人 画像情報教育振興協会．

> 