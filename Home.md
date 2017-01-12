<p>
    <br/>
</p>
<p>
    <span style="white-space: nowrap;">简介：此shell发布平台配合jenkins 发布，实现各类容器代码的发布包括切不局限于weblogic/websphere/tomcat/等。也可以发布php等类似的代码、相比ansible或者salt更加轻量级且可以根据自己需要进行开发。目前实现功能有：自动发布、自动回滚、服务管理等。</span>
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
<p>
    简易安装：
</p>
<p>
    <span style="white-space: nowrap;">客户端：</span>
</p>
<p>
    <span style="white-space: nowrap;">yum -y install mysql</span>
</p>
<p>
    <span style="white-space: nowrap;">yum -y install expect</span>
</p>
<p>
    <span style="white-space: nowrap;">yum -y install openssh-clients</span>
</p>
<p>
    <span style="white-space: nowrap;">yum -y install zip unzip</span>
</p>
<p>
    <span style="white-space: nowrap;">## 备份目录需要自己创建一个</span>
</p>
<p></p>
<p>
    <span style="white-space: nowrap;">服务端：</span>
</p>
<p>
    <span style="white-space: nowrap;">yum -y install expect</span>
</p>
<p>
    <span style="white-space: nowrap;">yum -y install openssh-clients</span>
</p>
<p>
    <span style="white-space: nowrap;">yum -y install zip unzip</span>
</p>
<p>
    <span style="white-space: nowrap;">yum -y install svn</span>
</p>
<p>
    <span style="white-space: nowrap;">yum -y install dos2unix</span>
</p>
<h5>
    <span style="font-size:14px;font-family:&#39;Calibri&#39;,sans-serif">&nbsp;<span>appdetailconfig.conf &nbsp;需要配置</span></span>
</h5>
<p>
    <span style="font-size:14px;font-family:&#39;Calibri&#39;,sans-serif"><span><br/></span></span>
</p>
<h5>
    <span>allconnect.conf </span><span style="font-family:宋体">文件配置</span>
</h5>
<p>
    <span style="font-family:宋体">配置为：</span>
</p>
<p>
    <span style="font-family:宋体">用户名</span> <span style="font-family:宋体">加密密码</span> <span>ip</span><span style="font-family:宋体">地址</span> <span style="font-family:宋体">连接端口</span>
</p>
<p>
    <span>&nbsp;</span>
</p>
<h5>
    <span>sftp.conf </span><span style="font-family:宋体">文件配置</span>
</h5>
<p>
    <span style="background:#D9D9D9">###&nbsp; sftp IP</span><span style="font-family:宋体;background:#D9D9D9">地址</span> <span style="font-family:宋体;color:red;background:#D9D9D9">配置为</span><span style="color:red;background:#D9D9D9">jenkins </span><span style="font-family:宋体;color:red;background:#D9D9D9">机器的</span><span style="color:red;background:#D9D9D9">IP</span><span style="font-family:宋体;color:red;background:#D9D9D9">地址</span><span style="background:#D9D9D9"> ###</span>
</p>
<p>
    <span style="background:#D9D9D9">SFTP_HOST_IP=10.80.2.230</span>
</p>
<p>
    <span style="background:#D9D9D9">&nbsp;</span>
</p>
<p>
    <span style="background:#D9D9D9">###&nbsp; sftp </span><span style="font-family:宋体;background:#D9D9D9">用户名</span> <span style="font-family:宋体;color:red;background:#D9D9D9">不需要变动</span><span style="background:#D9D9D9"> #####</span>
</p>
<p>
    <span style="background:#D9D9D9">SFTP_USER=root</span>
</p>
<p>
    <span style="background:#D9D9D9">&nbsp;</span>
</p>
<p>
    <span style="background:#D9D9D9">####&nbsp; sftp </span><span style="font-family:宋体;background:#D9D9D9">用户密码</span> <span style="font-family: 宋体;color:red;background:#D9D9D9">只要不为空即可</span><span style="background: #D9D9D9"> ####</span>
</p>
<p>
    <span style="background:#D9D9D9">SFTP_PASS=&#39;8&#39;</span>
</p>
<p>
    <span style="background:#D9D9D9">&nbsp;</span>
</p>
<p>
    <span style="background:#D9D9D9">###&nbsp; sftp </span><span style="font-family:宋体;background:#D9D9D9">主机存放对应的包目录</span> <span style="font-family: 宋体;color:red;background:#D9D9D9">不需要配置</span><span style="background:#D9D9D9">&nbsp; ###</span>
</p>
<p>
    <span style="background:#D9D9D9">SFTP_FILE_DIR=/root/.jenkins/jobs/jenkins_project_name1/workspace/target</span>
</p>
<p>
    <span>&nbsp;</span>
</p>
<h5>
    <span>db.conf </span><span style="font-family:宋体">文件配置</span>
</h5>
<p>
    <span style="background:#D9D9D9">###&nbsp; </span><span style="font-family:宋体;background:#D9D9D9">数据库主机名</span><span style="background:#D9D9D9"> ####</span>
</p>
<p>
    <span style="background:#D9D9D9">dbhost=10.80.6.150</span>
</p>
<p>
    <span style="background:#D9D9D9">&nbsp;</span>
</p>
<p>
    <span style="background:#D9D9D9">###&nbsp; </span><span style="font-family:宋体;background:#D9D9D9">数据库用户名</span><span style="background:#D9D9D9">&nbsp; ###</span>
</p>
<p>
    <span style="background:#D9D9D9">dbuser=root</span>
</p>
<p>
    <span style="background:#D9D9D9">&nbsp;</span>
</p>
<p>
    <span style="background:#D9D9D9">#### </span><span style="font-family:宋体;background:#D9D9D9">数据库密码</span><span style="background:#D9D9D9"> #####</span>
</p>
<p>
    <span style="background:#D9D9D9">dbpassword=root</span>
</p>
<p>
    <span style="background:#D9D9D9">&nbsp;</span>
</p>
<p>
    <span style="background:#D9D9D9">####&nbsp; </span><span style="font-family:宋体;background:#D9D9D9">数据库名</span><span style="background:#D9D9D9">&nbsp; #####</span>
</p>
<p>
    <span style="background:#D9D9D9">dbdatabase=mantence</span>
</p>
<p>
    <span>&nbsp;</span>
</p>
<p>
    <span style="font-family:宋体">这个配置文件可以根据自己创建的数据库进行更改，创建库的</span><span>sql</span><span style="font-family:宋体">如下：</span>
</p>
<p>
    <span style="background:#D9D9D9">DROP TABLE IF EXISTS `upgrade_record_table`;</span>
</p>
<p>
    <span style="background:#D9D9D9">CREATE TABLE `upgrade_record_table` (</span>
</p>
<p>
    <span style="background:#D9D9D9">&nbsp;&nbsp;&nbsp; `id` INT(11) NOT NULL AUTO_INCREMENT PRIMARY KEY, </span>
</p>
<p>
    <span style="background:#D9D9D9">&nbsp;&nbsp;&nbsp; `begin_time`&nbsp; VARCHAR(32) NOT NULL DEFAULT &#39;&#39; COMMENT &#39;</span><span style="font-family:宋体;background:#D9D9D9">发布开始的时间</span><span style="background:#D9D9D9">,</span><span style="font-family:宋体;background:#D9D9D9">每个任务只有唯一的一个</span><span style="background: #D9D9D9">time&#39;, </span>
</p>
<p>
    <span style="background:#D9D9D9">&nbsp;&nbsp;&nbsp; `package_name` VARCHAR(32) NOT NULL DEFAULT &#39;&#39; COMMENT &#39;</span><span style="font-family:宋体;background:#D9D9D9">发布的包名称</span><span style="background:#D9D9D9">&#39;,</span>
</p>
<p>
    <span style="background:#D9D9D9">&nbsp;&nbsp;&nbsp; `env_type` VARCHAR(32) NOT NULL DEFAULT &#39;&#39; COMMENT &#39;</span><span style="font-family:宋体;background:#D9D9D9">环境类型名称如</span><span style="background: #D9D9D9">tomcat&#39;,</span>
</p>
<p>
    <span style="background:#D9D9D9">&nbsp;&nbsp;&nbsp; `action_name` VARCHAR(32) NOT NULL DEFAULT &#39;&#39; COMMENT &#39;</span><span style="font-family:宋体;background:#D9D9D9">运行发布的</span><span style="background:#D9D9D9">action </span><span style="font-family:宋体;background:#D9D9D9">名称</span><span style="background:#D9D9D9">&#39;,</span>
</p>
<p>
    <span style="background:#D9D9D9">&nbsp;&nbsp;&nbsp; `ip` VARCHAR(32) NOT NULL COMMENT &#39;</span><span style="font-family:宋体;background:#D9D9D9">升级节点的</span><span style="background:#D9D9D9">IP</span><span style="font-family:宋体;background:#D9D9D9">地址</span><span style="background:#D9D9D9">,</span><span style="font-family: 宋体;background:#D9D9D9">记录对应节点</span><span style="background:#D9D9D9">IP</span><span style="font-family: 宋体;background:#D9D9D9">地址</span><span style="background:#D9D9D9">&#39;, </span>
</p>
<p>
    <span style="background:#D9D9D9">&nbsp;&nbsp;&nbsp; `check_flag` TINYINT DEFAULT 0 COMMENT &#39;</span><span style="font-family: 宋体;background:#D9D9D9">升级步骤检查标识，</span><span style="background: #D9D9D9">0 </span><span style="font-family:宋体;background:#D9D9D9">：</span> <span style="font-family:宋体;background:#D9D9D9">未执行，</span><span style="background:#D9D9D9">1:</span><span style="font-family:宋体;background:#D9D9D9">执行中，</span><span style="background:#D9D9D9">2</span><span style="font-family: 宋体;background:#D9D9D9">：执行成功</span> <span style="font-family: 宋体;background:#D9D9D9">，</span><span style="background:#D9D9D9">-1</span><span style="font-family: 宋体;background:#D9D9D9">：执行失败</span><span style="background:#D9D9D9">&#39;, </span>
</p>
<p>
    <span style="background:#D9D9D9">&nbsp;&nbsp;&nbsp; `backup_flag` TINYINT DEFAULT 0 COMMENT &#39;</span><span style="font-family: 宋体;background:#D9D9D9">升级步骤备份标识，</span><span style="background: #D9D9D9">0 </span><span style="font-family:宋体;background:#D9D9D9">：</span> <span style="font-family:宋体;background:#D9D9D9">未执行，</span><span style="background:#D9D9D9">1</span><span style="font-family:宋体;background:#D9D9D9">：执行中，</span><span style="background:#D9D9D9">2</span><span style="font-family: 宋体;background:#D9D9D9">：执行成功</span> <span style="font-family: 宋体;background:#D9D9D9">，</span><span style="background:#D9D9D9">-1</span><span style="font-family: 宋体;background:#D9D9D9">：执行失败</span><span style="background:#D9D9D9">&#39;, </span>
</p>
<p>
    <span style="background:#D9D9D9">&nbsp;&nbsp;&nbsp; `upgrade_flag` TINYINT DEFAULT 0 COMMENT &#39;</span><span style="font-family: 宋体;background:#D9D9D9">升级步骤升级成功标识，</span><span style="background: #D9D9D9">0 </span><span style="font-family:宋体;background:#D9D9D9">：</span> <span style="font-family:宋体;background:#D9D9D9">未执行，</span><span style="background:#D9D9D9">1</span><span style="font-family:宋体;background:#D9D9D9">：执行中，</span><span style="background:#D9D9D9">2</span><span style="font-family: 宋体;background:#D9D9D9">：执行成功</span> <span style="font-family: 宋体;background:#D9D9D9">，</span><span style="background:#D9D9D9">-1</span><span style="font-family: 宋体;background:#D9D9D9">：执行失败</span><span style="background:#D9D9D9">&#39;,</span>
</p>
<p>
    <span style="background:#D9D9D9">&nbsp;&nbsp;&nbsp; `rollback_flag` TINYINT DEFAULT 0 COMMENT &#39;</span><span style="font-family:宋体;background:#D9D9D9">升级步骤升级成功标识，</span><span style="background: #D9D9D9">0 </span><span style="font-family:宋体;background:#D9D9D9">：</span> <span style="font-family:宋体;background:#D9D9D9">未执行，</span><span style="background:#D9D9D9">1</span><span style="font-family:宋体;background:#D9D9D9">：执行中，</span><span style="background:#D9D9D9">2</span><span style="font-family: 宋体;background:#D9D9D9">：执行成功</span> <span style="font-family: 宋体;background:#D9D9D9">，</span><span style="background:#D9D9D9">-1</span><span style="font-family: 宋体;background:#D9D9D9">：执行失败</span><span style="background:#D9D9D9">&#39;,</span>
</p>
<p>
    <span style="background:#D9D9D9">&nbsp;&nbsp;&nbsp; `rollback_to_version` VARCHAR(32) NOT NULL DEFAULT &#39;&#39; COMMENT &#39;</span><span style="font-family:宋体;background:#D9D9D9">如果是回滚，则此处为回滚的版本号，与</span><span style="background:#D9D9D9">begin_time </span><span style="font-family:宋体;background:#D9D9D9">值类似</span><span style="background:#D9D9D9">&#39;,</span>
</p>
<p>
    <span style="background:#D9D9D9">&nbsp;&nbsp;&nbsp; `restart_flag` TINYINT DEFAULT 0 COMMENT &#39;</span><span style="font-family: 宋体;background:#D9D9D9">重启步骤，重启成功标识，</span><span style="background: #D9D9D9">0 </span><span style="font-family:宋体;background:#D9D9D9">：</span> <span style="font-family:宋体;background:#D9D9D9">未执行，</span><span style="background:#D9D9D9">1</span><span style="font-family:宋体;background:#D9D9D9">：执行中，</span><span style="background:#D9D9D9">2</span><span style="font-family: 宋体;background:#D9D9D9">：执行成功</span> <span style="font-family: 宋体;background:#D9D9D9">，</span><span style="background:#D9D9D9">-1</span><span style="font-family: 宋体;background:#D9D9D9">：执行失败</span><span style="background:#D9D9D9">&#39;</span>
</p>
<p>
    <span style="background:#D9D9D9">) ENGINE=MYISAM DEFAULT CHARSET=utf8 COMMENT &#39;</span><span style="font-family:宋体;background:#D9D9D9">升级记录表</span><span style="background:#D9D9D9">&#39;;</span>
</p>
<p>
    <br/>
</p>