### <center>Instructions for use </center>

> Etcd is an open source distributed unified key-value store for shared configuration, service discovery and scheduling coordination of distributed systems or computer clusters. Etcd helps facilitate more secure automatic updates, coordinates host scheduling, and helps set up an overlay network for containers.

> Etcd is a core component of many other projects. Most notably, it is the primary data store for Kubernetes and the de facto standard system for container orchestration. Using ETCD, cloud-native applications can maintain more consistent uptime and functionality in the event of a single server failure. Applications read data from etCD and write data; distributed configuration data provides redundancy and flexibility for node configuration.

#### Installation Environment Requirements
> macOS 11.0+

#### App Download
> [APP Store][1]

> #### ![config!](https://user-images.githubusercontent.com/26895243/166102962-09524fbd-7956-44a8-99f6-6fcfbeb4401e.gif)

#### Features
> #### KV key value flexible operation
> * Supports operations such as adding, deleting, modifying, and viewing etcd's KV key values. Support batch import key-value, batch export key-value.
>
> #### Cluster member management
> * Increase the addition, deletion, modification and inspection of etcd cluster members, as well as cluster resources, leader status, etc.

> #### Ease of use
> * User interaction is only required when absolutely necessary.

> #### log monitoring
> * Added audit log, and increased operator feedback on exceptions and result information such as etcd database operations

> #### Features
> * Increase the use of terminal operations and etcd resource list

> #### Comments and Feedback
> * Comments and feedback are welcome [issues][2], we will pay close attention
> * There is a place for the use process, and you are welcome to give feedback and ideas in time [idea][4], which will be updated at any time

> #### install etcd
> - install with brew
> * Determine if brew has the etcd package: brew search etcd
> * install brew install etcd
> * run etcd ![service!](../instructions/etcd_1.png)
> * start etcd applications brew services start etcd
> * stop an application brew services stop
> * View etcd service etcdctl endpoint health ![service!](../instructions/etcd_2.png)
>
 
> #### etcdWp common configuration <img width="1421" alt="etcd_creat" src="https://user-images.githubusercontent.com/26895243/166102995-47c3d123-46fe-4644-b887-0017afdfce71.png">
> #### etcdWp Homepage <img width="1421" alt="etcd_show" src="https://user-images.githubusercontent.com/26895243/166103016-de5a5753-8924-4f2e-8163-fd9b2d807bef.png">
> #### etcd put key value <img width="730" alt="etcd_put_value" src="https://user-images.githubusercontent.com/26895243/166103061-4f55bbb4-991e-4179-9904-517b369b10e8.png">
> #### etcd display interface ![etcd_detail_show](https://user-images.githubusercontent.com/26895243/166103028-ffdf5948-2f7c-49d3-b1b7-fa1bc8223d7c.png)
> #### etcd update key ![etcd_revise_icon](https://user-images.githubusercontent.com/26895243/166103044-df1faf3a-b8e9-4e48-bbaf-6a07985c5b9c.png)


> #### Feedback
> Please contact us: [issues][3]
> Email address: [email][2]



[1]: https://apps.apple.com/cn/app/etcdwp/id1617626187?mt=12
[2]: workpieces_app@yeah.net
[3]: https://github.com/workpieces/etcdWp/issues
[4]: https://github.com/workpieces/etcdWp/issues
