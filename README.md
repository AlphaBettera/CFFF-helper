# CFFF-helper
CFFF Handbook for green hand

1  Workbuddy设置CFFF新手指南

复旦 CFFF Token 平台 http://console.cfff.fudan.edu.cn/token/v1（OpenAI 兼容接口） 
可用模型以平台模型列表为准（当前含 qwen3.8-27b、glm-5.3-flash、deepseek-v4-flash）

https://alidocs.dingtalk.com/i/nodes/OG9lyrgJPz0YnL7xFlpm6adAWzN67Mw4
这是原版说明，依样画葫芦设置了但是根本运行不了。

于是我灵机一动，用魔法来打败魔法。终于设置成功了。
需要注意的一点是：输入要选128k！否则会出现测试是成功的，但是却无法调用。
这份《Workbuddy设置CFFF新手指南》，就是用workbuddy写的。

2 cfff 校内网 Token 配置新手指南（DeepSeek Harness 版）

本指南只讲一件事：怎么把你的 token（API Key）填进 DeepSeek Harness，连上 cfff 校内网的模型服务。 全程约 5 分钟，不需要改代码，不需要命令行（有备选的命令行方式）。

deepseek Harness配置成功，输入填128k，模型id就是模型正式名称。
配置出现绿点，并不代表成功，可以问dsh是否配置成功。
不成功就把错误代码copy到免费网页版去问，然后就知道问题在哪里了。

dsh比wb更轻快！我的14年的老苹果也运行的很好！秒出新手指南。
