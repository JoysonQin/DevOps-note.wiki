Welcome to the DevOps-note wiki!

测试环境：http://10.8.1.248:8004/project/list

DevOps运维自动化平台项目：
梳理OP现有流程，实施方案
CMDB——》工具链——》流程——》应用管理——》持续交付

1.CMDB 资源管理
	机房，机柜，物理机，虚拟机，网络设备，存储设备，集群管理
	Agent自动发现（物理机，虚拟机）
	集群管理（k8s api）
2.Admin后台管理
	IP网段管理，属性管理（枚举），账号管理，权限管理，
3.持续交付
	1.工具模块：（工具in/out参数）
	脚本工具。支持shell，python，java，powerShell脚本
		1.shell：ProcessBuilder 执行shell
			分本地执行和要部署的节点执行（sshpass copy到目标服务器，然后执行sh命令）
		2.java：Interpreter 执行java，解释执行。
			Interpreter可以设置参数，然后参数可以在工具栏中直接调用。
			把applicationContextAware做为参数传进去，就可以拿到spring管理的所有bean，就可以执行想执行的method了。
			然后执行Intepreter.eva(String java脚本内容);返回结果为java脚本的return。
		3.python：和shell类似
		4.powerShell：执行python脚本telnet登录windows服务器，copy powershell脚本到windows服务器，
		
		工具执行的结果放redis，页面历史任务不断去刷新log。
		
	2.流程模块：（流程参数）
	虚拟机部署：
		1.虚拟机初始化 
			1）创建虚拟机：分配IP。IP池。
						调用Xenserver的api，创建好虚拟机后需要修改相关配置信息如网卡，当时大川通过vnc的rfc数据包，图形化解析控制台，通过这样与创建的虚拟机交互。
							存在问题：由于不同版本的centOS的rfc不一样，同时，解析rfc存在bug。
							解决方案：固定Xenserver模板的ip，创建后修改网络
			2）免密登录
			3）虚拟机初始化（初始化zabbix, jdk, 主机名等java运行环境和监控配置 	）
			
		2.虚拟机部署
			1）应用打包：git clone项目到本地服务器，maven打包
			2）copy 打包好的jar到目标服务器
			3）部署jar：优雅启动，生成启动脚本，执行shell脚本（tomcat和springboot启动）
			4）生成nginx的模块 文件，复制到nginx服务器，reload nginx文件，一个主的nginx文件，利用include方式，引用子的nginx文件（include server/*.conf）
		
		3.springboot 灰度发布
			git打包--去除发布节点的nginx配置---发布部署---人工确认发布成功---生成灰度的nginx配置文件（决定哪些用户进入某几个节点，不同的策略随机性，按照一定比例筛选用户）---中间有后台管理，可以动态调整nginx（lua脚本），不断调整用户可以访问的服务器
			
	Docker部署（k8s集群）：
		1.git打包--获取k8s集群的registry地址（类似github地址，仓库存的是docker image）---
			拷贝jar到本地---创建镜像并push到registry---获取k8s的master地址--分是否对外提供访问创建pod并启动容器--修改nginx--修改dns
		2.k8s扩缩容
		3.k8s集群角色（master-Etcd-Register-Node）
4.监控模块

5.IT运营分析

