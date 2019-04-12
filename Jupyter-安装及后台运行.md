# Little command

### 安装 jupyter 目录插件
```Shell
pip install jupyter_contrib_nbextensions
jupyter contrib nbextension install --user --skip-running-check
```

### 后台运行jupyter服务
```Shell
jupyter notebook --no-browser --port 8889 --ip=* > jupyter-log 2>&1 &
```

## Reference
1. [安装jupyter目录插件](https://www.jianshu.com/p/7687c6bec65e)