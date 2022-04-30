### <center>使用说明  </center>

> Etcd是一种开源的分布式统一键值存储，用于分布式系统或计算机集群的共享配置、服务发现和调度协调。Etcd有助于促进更安全的自动更新，协调主机调度，并帮助设置容器的覆盖网络。

> Etcd是许多其他项目的核心组件。最值得注意的是，它是Kubernetes的主要数据存储，也是容器编排事实上的标准系统。使用ETCD，云本地应用程序可以在单个服务器发生故障时保持更一致的正常运行时间和功能。应用程序从etCD读取数据并写入数据;分布式配置数据为节点配置提供冗余性和灵活性。

#### 安装环境要求
> macOS 11.0+

#### 应用下载

> [APP Store][1]

> #### ![config!](https://user-images.githubusercontent.com/26895243/166102962-09524fbd-7956-44a8-99f6-6fcfbeb4401e.gif)

#### 功能介绍
> #### KV键值灵活操作
> * 支持增加、删除、修改、查看etcd的KV键值等操作。支持批量导入key-value，批量导出key-value。
> 
> #### 集群成员管理
> * 增加etcd集群成员的增删改查，以及集群资源、leader状态等。

> #### 便于使用
> * 只有在绝对必要时才需要用户交互。

> #### 日志监控
> * 增加审计日志，增加操作员对etcd数据库操作等异常和结果信息的反馈

> #### 特征
> * 增加终端操作和etcd资源列表的使用

> #### 意见与反馈
> * 欢迎大家评论反馈问题[issues][2]，我们会密切关注
> * 使用过程有足的地方，欢迎大家及时反馈意见与想法[idea][4]，会随时更新

> ####安装 etcd 
>   - 使用brew安装 
>    * 确定 brew 是否有etcd包： brew search etcd 
>    * 安装 brew install etcd 
>    * 运行 etcd ![service!](../instructions/etcd_1.png)  
> 	  * 启动etcd个应用 brew services start etcd  
> 	  * 停止某个应用 brew services stop  
> 	  * 查看etcd 服务 etcdctl endpoint health ![service!](../instructions/etcd_2.png)  
>
 
> #### etcdWp通用配置  <img width="1421" alt="etcd_creat" src="https://user-images.githubusercontent.com/26895243/166102995-47c3d123-46fe-4644-b887-0017afdfce71.png">

> #### etcdWp首页  <img width="1421" alt="etcd_show" src="https://user-images.githubusercontent.com/26895243/166103016-de5a5753-8924-4f2e-8163-fd9b2d807bef.png">

> #### etcd put键值  <img width="730" alt="etcd_put_value" src="https://user-images.githubusercontent.com/26895243/166103061-4f55bbb4-991e-4179-9904-517b369b10e8.png">

> #### etcd 显示界面  ![etcd_detail_show](https://user-images.githubusercontent.com/26895243/166103028-ffdf5948-2f7c-49d3-b1b7-fa1bc8223d7c.png)

> #### etcd 更新键值 ![etcd_revise_icon](https://user-images.githubusercontent.com/26895243/166103044-df1faf3a-b8e9-4e48-bbaf-6a07985c5b9c.png)


> #### 问题反馈
> 请联系我们：[issues][3]  
> 邮箱地址: [email][2]



[1]: https://apps.apple.com/cn/app/etcdwp/id1617626187?mt=12
[2]: workpieces_app@yeah.net
[3]: https://github.com/workpieces/etcdWp/issues
[4]: https://github.com/workpieces/etcdWp/issues
