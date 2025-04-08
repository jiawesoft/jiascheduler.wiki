
## 编辑作业


### 执行回调

有些用户需要在作业执行完毕后触发一些自定义动作，如上传日志，im或邮箱消息通知。

用户可以设置在作业执行完毕后调用回调接口，jiascheduler在请求回调服务时会通过POST请求发送执行结果。用户可以根据回调服务的入参获得作业的执行状态，然后再进行具体的功能开发。

**回调有两种触发场景**
1. 全部触发
   所有的作业执行完毕后都会触发回调通知
2. 仅在失败时触发
   仅当作业执行完毕且退出码非0的情况下才会触发

**请求认证**

回调请求支持设置请求头，你可以通过请求头实现一些简单的接口认证机制，如Basic Auth



**回调接口入参**

```
{
    "base_job": {
        "args": {},
        "bundle_script": null,
        "code": "# type your code\necho hello world",
        "completed_callback": {
            "enable": true,
            "header": {
                "token": "hello"
            },
            "trigger_on": "all",
            "url": "http://localhost:9191/helloworld"
        },
        "created_time": "2025-04-07T15:30:11+08:00",
        "created_user": "admin",
        "display_on_dashboard": false,
        "eid": "j-L-vgMoFwKt",
        "executor_id": 1,
        "id": 1,
        "info": "",
        "is_public": 0,
        "job_type": "default",
        "max_parallel": 1,
        "max_retry": 1,
        "name": "test",
        "team_id": 0,
        "timeout": 60,
        "updated_time": "2025-04-08T09:45:14+08:00",
        "updated_user": "admin",
        "upload_file": "",
        "work_dir": "",
        "work_user": ""
    },
    "bind_ip": "172.31.57.141",
    "bind_namespace": "default",
    "bundle_output": null,
    "created_user": "admin",
    "end_time": "2025-04-08T09:46:10.984570817+08:00",
    "exit_code": 0,
    "exit_status": "exit status: 0",
    "instance_id": "i-zs8AGYk4mf",
    "is_timeout": false,
    "next_time": null,
    "prev_time": null,
    "run_id": "20250408094610",
    "run_status": "Stop",
    "schedule_id": "s-78nCGe6Drm",
    "schedule_status": null,
    "schedule_type": "Once",
    "start_time": "2025-04-08T09:46:10.937480115+08:00",
    "stderr": "",
    "stdout": "hello world\n"
}
```
