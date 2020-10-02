Clause 服务中， sysdicts 模块使用 docker 镜像运行，并依赖于 [AVX指令集](https://github.com/chatopera/clause/files/5320674/AVX.pdf)，所以在开发和部署环境中，均需要保证 CPU 支持 [AVX指令集](https://github.com/chatopera/clause/files/5320674/AVX.pdf)。

## 检查方法

检查一台机器的CPU是否支持 AVX 指令集，执行命令
```
grep flags /proc/cpuinfo |grep avx
```

如果控制台没有打印任何输出，代表该机器CPU不支持 AVX 指令集。

![image](https://user-images.githubusercontent.com/3538629/94794715-d84e5e80-040e-11eb-9444-6ff10e5422b3.png)

如果有输出，代表该机器人支持 AVX 指令集，比如：

![image](https://user-images.githubusercontent.com/3538629/94794855-0cc21a80-040f-11eb-827f-1024c0f520ff.png)

该指令集在 2012年以后的机器上，普遍支持，比较常见。

# 下一步

[依赖环境](https://github.com/chatopera/clause/wiki/%E4%BE%9D%E8%B5%96%E7%8E%AF%E5%A2%83)