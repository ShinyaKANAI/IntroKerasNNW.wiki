# Azure MLを利用したTensorflow環境の構築方法

※以下の**太字**部分の操作を行って下さい。

**以下のURLからAzure ML Studioにサインイン**  
[Azure ML Studio](https://studio.azureml.net/)

**左上の「≡」→「Azure Machine Learning」→「Studio」をクリック**  
→「experiments」画面に移り変わります

**左列の「NOTEBOOKS」をクリック**  
→「notebooks preview」画面に移り変わります

**左下の「+NEW」をクリック**  
→画面下から「Microsoft Samples」のタイルが出てきます

**「Python 3 Blank Notebook」をクリック**  
→「Name Notebook」という枠が出てきます

**「NOTEBOOK NAME」欄に好きな名前を入力、チェックボタンをクリック**  
→新しいタブで「Jupyter」ノートブックが開きます

**左上の「File」→「Open」をクリック**  
→新しいタブで「Jupyter」のホーム画面が開きます

**右上の「New▼」→「Terminal」をクリック**  
→新しいタブで黒いコマンドライン画面が開きます

※ここからコマンドラインでの入力となりますので、  
**$ 以降のコマンドを入力し、「Enter」をタイプしてください**  
$より前に表示されるパスは省略します

```sh
# 現在のディレクトリの場所を確認
$ pwd
/home/nbuser

# 現在のディレクトリの中身を確認
$ ls -a
.  ..  .azureml  .bash_logout  .bashrc  .ipython  .jupyter  .jupyterlab.log  
.local  .nb.log  .profile  anaconda2_20  anaconda3_23

# tensorflowをインストールするディレクトリに移動
$ cd ~/.local/lib/python3.4/site-packages/

# 現在のディレクトリの場所を確認
$ pwd
/home/nbuser/.local/lib/python3.4/site-packages

# 現在のディレクトリの中身を確認
$ ls -a
.  ..

# tensorflowを現在のディレクトリにインストール
$ pip install tensorflow -t .
Collecting tensorflow
...(省略)...
Successfully installed  bleach-1.5.0 html5lib-0.9999999 markdown-2.6.9
numpy-1.13.1 protobuf-3.4.0 setuptools-36.2.7 six-1.10.0 tensorflow-1.3.0
tensorflow-tensorboard-0.1.4 werkzeug-0.12.2 wheel-0.29.0
# ↑のように表示されれば成功です

# tensorflowがインストールされているかを確認
$ ls |grep tensorflow
tensorflow
tensorflow-1.3.0.dist-info
tensorflow_tensorboard-0.1.5.dist-info

# コマンドラインを終了する
$ exit
exit
```

※コマンドラインの入力はここまでになります

**コマンドラインのタブを閉じる**

**「Jupyter」ノートブックのタブを開く**（自分でつけた名前のタブです）

**「Kernel」→「Restart」をクリック**  
→「Restart kernel?」という枠が出てきます

**「Restart」をクリック**

**In[ ]:「 」の中に以下のコードを記入し、「shift + enter」をタイプ**  
```python
import tensorflow as tf
tf.__version__
```
→以下のように表示されればインストールは成功です  
(2017年8月22日現在の最新バージョンは1.3.0)  
```Out[1]]: ‘1.3.0’```
