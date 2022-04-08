Apptainer是专为HPC设计的容器技术，它有管理简便，不像Docker那样需要启动Linux服务（docker）。普通用户可以简便地上传容器镜像文件，让后直接使用。

对于Enterprise Linux (RHEL、CentOS、Oracle Linux、Rocky Linux等），Apptainer安装包下载路径为：

- [Apptainer 1.0 EL7](https://skyformaip.com/skyform/apptainer-1.0.0-1.el7.x86_64.rpm)
- [Apptainer 1.0 EL8](https://skyformaip.com/skyform/apptainer-1.0.0-1.el8.x86_64.rpm)

确保每台需要运行Apptainer作业的节点上都安装了以上的Apptainer软件包。

## 制作镜像文件
镜像文件制作需要root权限。系统管理员可以自行制作，然后把镜像文件放到共享文件系统中。用户也可在自己有root访问权限的Linux服务器上制作镜像，然后上传到自己的HOME目录中。

```
apptainer build centos7.sif docker:centos:7
```
容器制作的方法请参考[Apptainer文档](https://apptainer.org/docs/user/main/build_a_container.html)。

## 递交Apptainer简单作业：
```
csub -I apptainer run /opt/containers/centos7.sif id
Job 4362 has been submitted to the default queue [medium].
Job 4362 is waiting to be started...
Job 4362 has started on host linux7.
uid=997(cadmin) gid=1006(grp_admin) groups=1006(grp_admin),1005(admin)
```

##递交Apptainer MPI作业：

AIP的MPI集成脚本impi-mpirun(支持Intel MPI、MPICH、MVAPICH）和ompi-mpirun（支持OpenMPI和IBM MPI）同时支持Apptainer容器作业。
递交作业时有三个环境变量或csub参数可以使用：
环境变量  | csub参数  |描述
---------|-----------|---
CB_SINGULARITY_IMAGE| -Si |指定Apptainer镜像文件绝对路径
CB_SINGULARITY_OPTIONS| -So |指定apptainer run命令行可选参数
APPTAINER_BIND| -Sb |指定容器中挂载主机上的目录(HOME不用挂载）

例子：
```
source /opt/openmpi/openmpi.env
csub -Si /opt/containers/centos7.sif -Sb /opt/openmpi -n 16 -I ompi-mpirun ./mympi_prog
```
