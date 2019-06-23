### 扫描验证接口

type | request | respond | method  
---- | ---- | ---- | ----
open | http://weburl/kzzc/scan | json | Get
cpuid |是| string | 控制单元的唯一识别码 24位
qrcode |是| string | 二维码扫描的结果
returun||||
code | 是| int | 是否成功请求
msg|	是|	string|	请求的结果
voice|	是|	string|	需要播报的内容
door|	是|	Int|	"是否开关门 0：不动作 1：开门 2：关门"
air|	是|	Int|	"是否开空调电 0：不动作 1：开空调电 2：关闭空调电"
socket|	是|	Int|	"是否开插座电 0：不动作 1：开插座电 2：关闭插座电"
lamp|	是|	Int|	"是否开室内灯电0：不动作1：开室内灯电2：关闭室内灯电"
- [ ] request argument
```
http:/weburl/kzzc/scancpuid=xxxx&qrcode=xxx
```
- [ ] respond result
```json

{
  “code”: 200,
  “msg”: “请求成功”,
  “voice”: “欢迎xxx光临茶室”,
  “door”: 1,
  “air”: 1,
  “socket”:1
  “lamp”: 1
}
```

### 定时心跳接口
> 定时心跳接口，每隔5s请求一次平台，平台可根据该请求判断该茶室是否在线，
并且在该茶室时间快到时，返回对于信息进行提示，该接口也可控制门及电路

type | request | respond | method  
---- | ---- | ---- | ----
open | http://weburl/kzzc/heartbeat | json | Get
cpuid|	是|	string|	控制单元的唯一识别码 24位
returun||||
code|	是|	int|	是否成功请求
msg|	是|	string|	请求的结果
voice|	是|	string|	需要播报的内容
door|	是|	Int|	"是否开关门0：不动作1：开门2：关门"
air|	是|	Int|	"是否开空调电0：不动作1：开空调电2：关闭空调电"
socket|	是|	Int|	"是否开插座电0：不动作1：开插座电2：关闭插座电"
lamp|	是|	Int|	"是否开室内灯电0：不动作1：开室内灯电2：关闭室内灯电"
- [ ] request argument
```
 http:/xxx/heartbeat?cpuid=xxxx
```

- [ ] respond result
```json
{
  “code”: 200,
  “msg”: “请求成功”,
  “voice”: “欢迎xxx光临茶室”,
  “door”: 1,
  “air”: 1,
  “socket”:1
  “lamp”: 1
}
```

### 升级检测接口
> 凌晨2点 定时请求平台 是否有升级

type | request | respond | method  
---- | ---- | ---- | ----
open | http://weburl/kzzc/update | json | Get
cpuid	|是	|string|	控制单元的唯一识别码 24位
version	|是	|string|	当前版本号
returun||||
code	|是	|int|	"是否有升级包0：没有1：有升级"
msg	|是	|string|	请求的结果
version	|是	|string|	升级版本
check	|是	|Int|	文件的校验码
updateUrl|是	|string|	升级包的下载地址

- [ ] request argument
```
 http:/xxx/update?cpuid=xxxx&version=xxx
```

- [ ] respond result
```json
{
  “code”: 1,
  “msg”: “请求成功”,
  “version”: “1.2.3”,
  “check”: 26,
  “updateUrl”: “http:/xxx/xxxx”,
}
```