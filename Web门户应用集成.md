## 配置应用

SkyForm AIP用户门户使用应用模板 + 脚本的方式实现应用集成。

应用模板是YAML格式，文件名为：应用名.yaml
，存放在/var/www/html/up/apps里。

用户登录后会自动扫描该目录中所有的.yaml文件，在桌面上生成相应的应用图标。

若
/var/www/html/up/apps/有子目录，每个子目录就形成一个桌面上的folder。如

<img src="https://github.com/skyformaip/skyformaip/blob/main/media/image24.png" style="width:5.30879in;height:1.22511in"
alt="Text Description automatically generated" />

![](https://github.com/skyformaip/skyformaip/blob/main/media/image2.emf)**警告**
门户使用应用名，即yaml文件的文件名而非全路径区别不同应用。务必保证不同子目录下没有相同名字的yaml应用模板。

桌面为：

<img src="https://github.com/skyformaip/skyformaip/blob/main/media/image25.png" style="width:5.76806in;height:2.73958in"
alt="A screenshot of a computer Description automatically generated with medium confidence" />

## 应用模板

应用模板里的内容有几个组成部分：

-   params_category: 应用参数分类

-   params: 应用参数

-   command_path：作业递交命令

-   common_params: 作业递交额外的参数和作业命令/作业脚本

-   cluster_params: 调度参数

-   gui: 是否为图形作业

-   url：直接web跳转

-   icon: 桌面图块

-   dir: 单个图标支持多个应用。如Batch.yaml

<!-- -->

-   url

> 若该参数存在，桌面上的图块只能双击打开新的浏览器标签页，并跳转到url所定义的值。其他操作（创建实例等）全部屏蔽。

-   icon

> icon的值为为：”image/png;base64, 图块的base64字串”
>
> 生成方法：准备一个64x64的图标图形PNG文件，在Linux上运行”base64
> 图形PNG文件” 生成base64字串。

-   gui

> 值为true或false。若是true，运行应用实例后会弹出图形窗口，否则不弹出图形窗口。

-   dir

> 子目录路径：存放多个应用的模板yaml文件

-   command_path

> AIP的作业递交命令，图形应用为: vncsub，纯命令应用为：csub

-   cluster_params:

> 调度参数：支持以下子参数：

1.  queue: 队列选择

> 里面的下一个参数为：
>
> options: 所有可用队列的列表

2.  mincpu：可选CPU核数，若该参数没有定义，则CPU核数不可选。

> 这个参数的值必须为：”1,”
>
> 图形界面里的CPU核数选择在/var/www/html/up/config.yaml里控制，由参数job_size_list控制
>
> 若需要让用户选择某些CPU核数，可以使用以下的例子里的格式：
```
  mincpu:
    options:
    - 1
    - 2
    - 4
    - 8
    value: 2
```
例子中，用户只能选择：1、2、4、8，缺省为2。

3.  cwd：作业运行时的工作路径。目前不用，桌面会把工作路径设成$HOME/WORK/jobdata/default/实例名

4.  runlimit：作业运行时限（分钟）。参数：

> options: 时限列表。
>
> 例子：
```
  runlimit:  
    options：  
    - 240  
    - 480  
    - 960
```
-   params_category:

> 应用参数分类
>
> name: 分类名，会显示在应用表单中。例子: StarCCM.yaml
>
> <img src="https://github.com/skyformaip/skyformaip/blob/main/media/image26.png" style="width:2.39596in;height:0.88199in"
> alt="Diagram, text Description automatically generated with medium confidence" />
>
> <img src="https://github.com/skyformaip/skyformaip/blob/main/media/image27.png" style="width:6.13226in;height:2.50707in"
> alt="Graphical user interface, application Description automatically generated with medium confidence" />
>
> id: 类别ID，用于params里的参数归类

-   params

> 应用参数

1.  category_id: 参数归类于哪一个params_category

2.  id：本参数的id，可用于代入命令行common_params，见后面的说明

3.  filed_label: 参数标签, 如上面例子中的”CPUs”和“输入文件”

4.  filed_type: 可选值为：

- select-single: 从value_range的多个值中选一个
- file-remote: 浏览并选择服务器上的一个文件

5.  value_type: 未来扩展用，目前的取值总为”字串行”

6.  value_range: 若filed_type为“select-single”,
    这个参数的值为逗号隔开的可选值，如："1,2,4,8,12,16,24,32,48,64,72"

7.  required: 参数是否为必选（true或false）

8.  readonly：参数否只读（true或false）

9.  app_cli:

- arg: 该参数app_cli_convert的结果直接自动加到common_params的最后
- var：该参数app_cli_convert的结果替代common_params中“@本参数ID”，如StarCCM.yaml中common_params里的@12

10. app_cli_convert: 该参数值的转换,
    如“$value“表示直接用用户选的值替代；“-i $value” 表示用（-i
    用户选的值）替代

-   common_params

> 递交参数和作业命令行。在作业命令或脚本之前的参数为csub/vncsub的参数。如
>
> -R "{hname==gsn017} @12 {hname!=gsn017}" -novnc none -o %J.out starccm-job
>
> 其中-R "{hname==gsn017} @12 {hname!=gsn017}" -novnc none -o
> %J.out为vncsub的参数，具体说明见csub(1)。这个例子中作业调度需要gsn017上的1个CPU核 +
> 应用参数ID
> 12中选的值（N）个非gsn017上的CPU核（即超算集群中的核），作业输出文件为：AIP作业号.out,
> 作业命令为starccm-job脚本

## 集成测试步骤

1.  编写应用yaml文件，可参考已有的文件。

2.  在云桌面打开，存成实例。实例文件存放在用户$HOME/projects/default/实例名.yaml里，这个文件格式与应用yaml格式类似，除了每个参数有实例中选的值外，增加了几个参数：

    1.  cluster_params: instance实例名

    2.  cluster_params: cwd 实例工作路径

    3.  AppName: 应用名

3.  运行命令：cbtool a c -f $HOME/projects/default/实例名.yaml

> 观察生成的作业递交命令是否有问题，尤其是应用参数的值是否正确代入了命令行。

4.  直接在shell中运行（3）中生成的命令递交作业，看是否成功。作业递交成功后可以在桌面的“我的作业“中看到。

AIP的一些命令行：

-   cqueues 查看配置的队列

-   chosts查看配置的主机

-   cusers -u all 查看所有用户当前状况

-   cresources 查看资源限制配置和使用情况

-   cjobs \<jobid\> 查看作业

## 应用集成排错

应用集成的yaml文件生成后，在用户界面里会自动发现。用其产生一个项目，项目的yaml文件在用户的HOME目录的projects/*应用名*
下。在命令行里执行：cbtool a c -f *project_yaml_fullpath*
观察其输出，看用项目yaml文件生成的作业递交命令行是否有问题。

进一步，可以在php/directRunProject.php里增加日志查看作业递交命令。第130行去掉注释（//）可以在/var/log/httpd/error_log中打印出JSON参数表，第151行去掉注释（//）可以在/var/log/httpd/error_log中打印出合成的作业递交命令。