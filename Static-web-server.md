<div align="center">
<img width="400" alt="Screenshot 2023-11-10 at 16 52 52" src="https://github.com/toge510/aws/assets/38236031/757738c8-5804-480d-9b91-cede44834a3e">
</div>

* VPC
  ![resource_map](https://github.com/toge510/aws/assets/38236031/295ba22d-6c33-44c6-a2a2-b0175424a3c1)
* Security Group ???????
* Key-Pair
* EC2
  * ssh ec2-user@< DNS name >
  * install nginx
    ```
    sudo amazon-linux-extras install nginx1 -y
    sudo systemctl enable --now nginx
    ```
* Target Group
  * target type: instance
  * select target instance
  * instance port: 80
* ELB
  * check with editing `/usr/share/nginx/html/index.html` file.
* Route53
  * host zone
  * record
  * endpoint: ALB
  * `nslookup -type=NS toge510test.site`
