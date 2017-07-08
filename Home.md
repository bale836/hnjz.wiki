Welcome to the hnjz wiki!

1. 安装Eclipse

2. 在Eclipse上安装PyDev
  Click Help->Install New Software....->Add... on Eclipse, then input:
    Name: PyDev
    Location:http://www.pydev.org/updates

3. pip install django

4. Windows上安# 装mysqlclient很麻烦(开发环境需要安装)，会出现很多头文件缺失的问题。最好的办法就是直接安装whl(Linux版本没有问题，可以用pip直接在线安装)：
下载地址：https://pypi.python.org/pypi/mysqlclient/1.3.9（1.3.10版本中没有支持python 2.7.x版本的whl，仅3.x，所以使用1.3.9版本）
然后直接用pip安装：
pip install mysqlclient-1.3.9-cp27-cp27m-win_amd64.whl

5. 在开发环境上，git clone https://github.com/bale836/hnjz.git