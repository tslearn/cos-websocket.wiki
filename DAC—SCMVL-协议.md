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


## DAC 客户端到服务器端的数据格式
### 数据类型 
Json
### 数据格式
```javascript
{
  D: string,
  A: ? Array<number|string|boolean|Date|Array<number|string|boolean|Date>|HashMap>,
  C: ? number,
}
```
##### D 服务器目的地址
定义如下
```text
D ::= <TargetName-MethodName>
TargetName ::= [_a-zA-Z]{1, 512}
MethodName ::= [a-zA-Z]{1, 512}
```
##### A 调用参数
##### C 回调参数
定义如下
```text
C ::= 1 - (2^53-1)
```

## SCMVL 服务器端到客户端的数据格式
#### 数据类型 
Json
#### 数据格式
```javascript
{
  S: ? boolean,
  C: ? number,
  M: string,
  V: ? number|string|boolean|Date|Array<number|string|boolean|Date>|Object,
  L: ? string
}
```





