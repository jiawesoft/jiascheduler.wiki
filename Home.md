Welcome to the jiascheduler wiki!

## 什么是jiascheduler

jiascheduler 是一款用rust编写的开源任务调度平台，支持同时推送用户脚本到数以万计的实例运行，并实时收集执行的结果。

jiascheduler 执行脚本的节点不需要都在同一个网络，其内部设计了一个精巧的网络穿透模型可以用一个控制台管理不同子网的节点；举例，你可以在jiascheduler.iwannay.cn 同时往腾讯云，
阿里云，亚马逊云推送脚本执行，当然你可以往家里的电脑部署脚本执行。

为了方便对节点进行管理，jiascheduler同时提供了一个功能强大的webssh终端，支持多会话操作，分屏，上传，下载等。

## 一点小小的尝试

你现在可以直接把你的个人电脑（linux，mac？很快会有的）接入jiascheduler线上演示地址。
```bash
## 仅使用作业调度能力
./jiascheduler-agent --comet-addr ws://115.159.194.153:3000 --assign-username guest --assign-password guest

## 使用作业调度能力和webssh能力
./jiascheduler-agent --comet-addr ws://115.159.194.153:3000 --assign-username guest --assign-password guest --ssh-user your_ssh_user --ssh-port 22 --ssh-password your_ssh_user_password --namespace home
```

jiascheduler服务器并不会保存你的电脑的密码

