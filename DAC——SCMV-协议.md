## 目标
该协议定义客户端和服务器端RPC通信的数据格式

## DAC 客户端到服务器端的数据格式
#### 数据类型 
Json
#### 数据内容
```javascript
{
  D: string, // 代表RPC在服务器上的目的地
  A: Array<number|string|boolean|Date|Array<?>|Object>,
  C: number
}
```




