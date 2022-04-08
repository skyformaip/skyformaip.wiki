## 系统准备

安装所需系统软件和服务：

依赖的软件包：

-   php

-   httpd

-   python3

-   python36-numpy

-   php-pecl-yaml

```
yum -y install epel-release
yum -y install httpd php php-pecl-yaml python3 python36-numpy
```

注意：php-pecl-yaml必须先安装了epel-release之后才能从网上安装。

为了安全，修改httpd配置/etc/httpd/conf/httpd.conf，删除词”Indexes”，禁止浏览器端浏览任何子目录：

```
# The Options directive is both complicated and important. Please see
# http://httpd.apache.org/docs/2.4/mod/core.html#options
# for more information.
#
Options FollowSymLinks
```
重启httpd服务：
```
systemctl start httpd
systemctl enable httpd
```
<img src="https://github.com/skyformaip/skyformaip/blob/main/media/image3.png" style="width:0.22917in;height:0.22917in" />**注意**
web门户需要开放所有端口。若因为有防火墙只允许单端口访问，参考第6.4节。

## 如果web门户不是管理节点，安装AIP客户端

![](https://github.com/skyformaip/skyformaip/blob/main/media/image2.emf)**警告**
如果节点上已经安装了AIP服务，请跳转下一节。

在AIP包解压的目录下，运行client-install。运行过程中需要输入主master和第2master的主机名和相应的IP地址。例子见下：

<img src="https://github.com/skyformaip/skyformaip/blob/main/media/image12.png" style="width:200px;height:50px;"
alt="Text Description automatically generated" />

安装完后，重新登录更新环境，就可以运行测试命令aip cluster info。

## 安装Web门户

安装GUI文件

```
./aip-portal.run
```

## 禁止root登录

为了安全，缺省的安装允许root登录门户。若要禁止root用户登录，修改/var/www/html/config.yaml:
```
root_access: no
```
## 用户终端使用容器

为保障安全，用户终端可以使用Apptainer容器。配置方法如下：

<img src="https://github.com/skyformaip/skyformaip/blob/main/media/image13.png" style="width:5.76806in;height:4.69375in"
alt="A picture containing graphical user interface Description automatically generated" />

在web服务器上安装Apptainer:

```
yum install -y http://skyform.ca/skyform/apptainer-1.0.0-1.el7.x86_64.rpm
```

建立容器镜像：
```
mkdir /opt/containers
apptainer build /opt/containers/centos7.sif docker://centos:7
```
修改/var/www/html/config.yaml，配置参数tty_cmd，最后一行去掉头部的#。例子：
```
tty_cmd: apptainer shell --pid -B '/opt,/usr,/lib64' --env PATH=$PATH /opt/containers/centos7.sif
```

## 测试

在浏览器中使用机器IP访问安装好的SkyForm Web用户门户：

http://\<gui_server\>

<img src="https://github.com/skyformaip/skyformaip/blob/main/media/image15.png" style="width:5.76806in;height:3.87986in"
alt="Diagram Description automatically generated with medium confidence" />

点击“管理员登录”，跳到管理员登录页面：

<img src="https://github.com/skyformaip/skyformaip/blob/main/media/image16.png" style="width:5.76806in;height:3.34653in"
alt="Graphical user interface Description automatically generated" />

Web门户使用操作系统的用户和密码登录。登陆后会显示系统仪表盘

<img src="https://github.com/skyformaip/skyformaip/blob/main/media/image17.png" style="width:5.76806in;height:3.39653in"
alt="A screenshot of a computer Description automatically generated" />