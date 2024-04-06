## NFS server

* ami: amzn2-ami-kernel-5.10-hvm-2.0.20240329.0-x86_64-gp2
* instance type: t2.micro
* private ip: 10.0.0.25
* user-data
  ```
  #!/bin/bash
  echo ECS_CLUSTER=nginx-test >> /etc/ecs/ecs.config
  ```

t2.micro

```
yum install nfs-utils -y
vi /etc/exports
```
```
/share 10.0.0.0/16(rw)
```
```
systemctl start nfs
```

参考： 
* https://docs.aws.amazon.com/ja_jp/AmazonECS/latest/developerguide/launch_container_instance.html
* https://dev.classmethod.jp/articles/amazon-ecs-optimized-linux-2022-ami-available-preview/

## ECS on EC2を準備