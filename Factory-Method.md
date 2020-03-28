### summary
生成するオブジェクトごとにファクトリを用意することで、オブジェクトの生成処理を柔軟に行う

### example(class diagram)
![composit class diagram](https://github.com/bigw00d/software-design-tips/blob/master/img/example_factorymethod_classes.png)
※新たにCustom Profileを追加しても他のProfileと同様に扱うことができる

### code
```
public void handleMessage(Message message) {
　　BluetoothProfile profile = BluetoothFactory.create(message.type);
　　BluetoothDevice device = profile.analyze(message.obj);
　　if (device.type == DEVICE_TYPE_A2DP) {
　　　　　：
```
