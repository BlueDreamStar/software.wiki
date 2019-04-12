# Pytorch 安装

## 下载Pytorch并上传
可以通过链接 [torch-1.0.0-cp27-cu80-x86_64](https://download.pytorch.org/whl/cu80/torch-1.0.1.post2-cp27-cp27m-linux_x86_64.whl) 下载并上传至自己的服务器中，或者通过 scp从服务器上获取，命令如下：
```Shell
scp File_Path/torch-1.0.0-cp27-cp27mu-linux_x86_64.whl Your_Path
```
## 安装
```Shell
pip install torch-1.0.0-cp27-cp27mu-linux_x86_64.whl
```

# GCC升级
```Shell
vim  ~/.bash_profile
```
## 修改PATH
```Vim
export PATH=GCC_LIB/gcc48/bin:$PATH 
```

```Shell
source ~/.bash_profile
```

# 修改~/.bashrc
```Shell
vi ~/.bashrc
```
## 添加修改执行依赖路径
```Shell
GCC_LIB='/opt/compiler/gcc-4.8.2/lib/ld-linux-x86-64.so.2 --library-path /opt/compiler/gcc-4.8.2/lib'
alias python='$GCC_LIB Your_Python_Path'
```
## 设置生效

```Shell
source ~/.bashrc
```