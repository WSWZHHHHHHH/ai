从整洁架构的设计来说,只有具体的User,order ...的repos， 继承通用的Repos 接口,  同样的，只有具体的 work a   agent  ，继承通用的agent.xxx, 本质上都是调用对象的某种能力，其中管理某种数据是很重要的功能
在基础设施的实现上,不论是进程内的数据库，还是通过网络协议的数据库,同样不论是mpc 还是acp ? 
<img width="1320" height="649" alt="image" src="https://github.com/user-attachments/assets/054230d1-166a-4317-aee2-1398e87c3e03" />

<img width="1097" height="705" alt="image" src="https://github.com/user-attachments/assets/51057540-7b95-4b1f-8ec3-b0bb1489c020" />

