<p>
    <br/>
</p>
<p>
    <span style="white-space: nowrap;">简介：此shell发布平台配合jenkins 发布，实现各类容器代码的发布包括切不局限于weblogic/websphere/tomcat/等。也可以发布php等类似的代码、相比ansible或者salt更加轻量级且可以更加自己需要进行开发。目前实现功能有：自动发布、自动回滚、服务管理等。</span>
</p>
<p>
    <span style="white-space: nowrap;">对应单个应用的发布，简单直接、安装方便、调试简单。</span>
</p>
<p>
    <span style="white-space: nowrap;"><br/></span>
</p>
<p>
    <span style="white-space: nowrap;"><br/></span>
</p>
<p>
    <span style="white-space: nowrap;">功能简介:</span>
</p>
<p>
    <span style="white-space: nowrap;">控制台端（server端）：</span>
</p>
<p>
    <span style="white-space: nowrap;">功能如下：</span>
</p>
<p>
    <span style="white-space: nowrap;">1、用户输入检查，错误需要有明确提示；</span>
</p>
<p>
    <span style="white-space: nowrap;">2、脚本怎么运行？ 需要 –help 能够查看；</span>
</p>
<p>
    <span style="white-space: nowrap;">3、配置文件配置的检查，配置错误需要提示；</span>
</p>
<p>
    <span style="white-space: nowrap;">4、从FTP取应用包，并且尝试解压是否正常，将客户端运行程序和应用包压缩打包发送至客户端。</span>
</p>
<p>
    <span style="white-space: nowrap;">5、远程解压包，并且调用客户端程序，进行环境运行的检查，同时进行日志的远程获取和远程结果获取（客户端检查OK 后，回传检查后的结果文件）；有结果后，表示server端和client端连接及运行环境正常；</span>
</p>
<p>
    <span style="white-space: nowrap;">6、执行远程调用对应的用户输入的步骤，如：check（应用环境检查）、backup(应用备份)、upgrade(应用的发布)、start、stop、rollback、upgrade_serial、start_serial、rollback_serial等等，同时仍然不断的等待和获取远程结果和日志。</span>
</p>
<p>
    <span style="white-space: nowrap;"><br/></span>
</p>
<p>
    <span style="white-space: nowrap;"><br/></span>
</p>
<p>
    <span style="white-space: nowrap;">client端：</span>
</p>
<p>
    <span style="white-space: nowrap;">1、执行对应的操作，如：check/backup/upgrade/start/stop等等上面的步骤，首先是要进行检查配置文件和本机是否对应，如应用的目录、操作用户、备份目录等等。</span>
</p>
<p>
    <span style="white-space: nowrap;">2、每执行一步需要将结果写入到表中，记录当前进度；</span>
</p>
<p>
    <span style="white-space: nowrap;">3、需要进行各个客户端之间进行同步，比如现在进行发布操作，应用部署了2个节点，现在一个节点应用检查时候就已经报错，另一个节点却在进行发布操作，这样会导致同一个应用程序不一致或者需要手工对单个节点回滚。所以执行下一个步骤之前，必须等到其他节点也执行完了这个步骤。</span>
</p>
<p>
    <span style="white-space: nowrap;">4、执行完成（成功、失败）需要将结果反馈到服务端，并且写入到记录表中，这样，其他节点就能同步状态。</span>
</p>
<p>
    <span style="white-space: nowrap;">5、发布完成后，需要进行临时文件的清理，以免占用磁盘空间；</span>
</p>
<p>
    <span style="white-space: nowrap;"><br/></span>
</p>
<p>
    <span style="white-space: nowrap;"><br/></span>
</p>
<p>
    <span style="white-space: nowrap;">安装：</span>
</p>
<p>
    <span style="white-space: nowrap;"><br/></span>
</p>
<p>
    <span style="white-space: nowrap;">交流qq群：304668217</span>
</p>
<p>
    <br/>
</p>