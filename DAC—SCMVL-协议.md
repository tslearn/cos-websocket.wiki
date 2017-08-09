## 目的
该协议定义客户端和服务器端通信的数据格式

## 数据类型定义
### 基本类型
##### string 字符串类型
##### number 数值类型
##### Date 时间类型
##### boolean 布尔类型
### 集合类型
##### Array 数组类型
##### Map 对象类型


## DAC: Client to server data protocol
### Data Type
Json
### Data Format
```javascript
{
  D: string,
  A: ? Array<number|string|boolean|Date|Array<number|string|boolean|Date>|HashMap>,
  C: ? number,
}
```
#### D: Server method path
```text
Definition:
D ::= <TargetName-MethodName>
TargetName ::= [_a-zA-Z]{1, 512}
MethodName ::= [a-zA-Z]{1, 512}
```
#### C: Callback Handler
```text
Definition:
C ::= 1 - (2^53-1)
```
#### A: Method Arguments

## SCMVL: Server to client data protocol
### Data Type 
Json
### Data Format
```javascript
{
  S: ? boolean,
  C: ? number,
  M: string,
  V: ? number|string|boolean|Date|Array<number|string|boolean|Date>|Object,
  L: ? string
}
```





