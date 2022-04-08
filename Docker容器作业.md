为了安全，AIP运行容器作业是使用与作业递交用户相同的uid和gid，这样即使容器挂在了主机上的文件夹，容器里的用户也不可逾越文件访问权限。

递交容器作业时用户需要指定容器镜像名，容器镜像名可以用环境变量CB_DOCKER_IMAGE或者csub的参数-di。例子：

```
$ csub -I -di centos:6 cat /etc/redhat-release
Job 4354 has been submitted to the default queue [medium].
Job 4354 is waiting to be started...
Job 4354 has started on host linux7.
CentOS release 6.10 (Final)
```
在运行Docker作业时，容器的CPU、GPU、内存等资源都由调度器根据资源调度来设定。用户可以在容器运行时看到所有容器进程和资源使用情况。命令
cjobs -l显示容器id和所有容器中的进程号。aip j i -p <jobid>显示所有容器进程的详细资源使用。

容器作业可以使用所有作业命令对其操作。
