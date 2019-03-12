# 常见问题

## 米家app提供的每个API都有个对应的api level，这个是什么意思？
>每一个版本的米家app都有一个对应的插件api level，只有低于这个api level的插件才能在此版本的米家app运行。
>
>当米家app给插件提供新的API时，我们会修改整个app的api level，确保插件不会在低版本的米家app调用这些API。


## 添加通用的打开设备安全设置接口
>1. 调用新版设置页面接口，传入参数"security_setting_enable"，打开安全设置选项
>```
>Intent intent = new Intent();
>intent.putExtra("security_setting_enable",true);
>mHostActivity.openMoreMenu2(menus, true, REQUEST_MENUS, intent);
>```
>2. 在需要验证pincode的页面onCreate()中调用如下接口    
>```
>mHostActivity.enableVerifyPincode(); 
>```

## 更新了微信sdk库，如果使用下面的接口插件要更新插件，否则会crash
>```
>XmPluginHostApi.java
>/**
> * 在ApiLevel:25后升级了微信sdk，有用到这个接口的必须更新插件sdk适配，发布新版插件并且修改minPluginSdkApiVersion为25
> * ApiLevel:20 创建米家app注册的微信接口
> */
>public abstract IWXAPI createWXAPI(Context context, boolean bl);
>```

## 蓝牙设备的固件升级（OTA），插件如何处理？
>请参考[蓝牙固件升级API](https://github.com/MiEcosystem/NewXmPluginSDK/blob/master/API%E5%BC%80%E5%8F%91%E6%96%87%E6%A1%A3/%E8%93%9D%E7%89%99%E5%9B%BA%E4%BB%B6%E5%8D%87%E7%BA%A7API.md)
>
>米家app不支持插件后台Service运行固件升级，只能在Activity中执行固件升级。

## 插件是否允许访问自己的后台服务器？
>插件禁止直接访问自己的网络服务，需要进行后台对接，否则无法通过审核，详情请咨询小米智能家庭后台工作人员。

## 为什么插件在高版本Android系统可以下载运行，在低版本Android就一直下载失败？
>请检查插件工程的build.gradle脚本，确保minSdkVersion参数配置与米家app保持一致，目前米家app的minSdkVersion为15

## 不符合小米蓝牙标准协议的插件如何获取设备信息
>1. 在设备列表调起插件，消息为 `IXmPluginMessageReceiver.LAUNCHER`
>
>2. 在设备分组列表调起插件，消息为 `IXmPluginMessageReceiver.MSG_BLUETOOTH_PAIRING`
>插件可通过 `intent.getParcelableArrayListExtra("devices"); ` 获取到该分组下的设备列表
>
>3. 当设备配对或建立连接成功后需调用 `XmPluginHostApi.instance().notifyBluetoothBinded(mac, token);`将设备的mac和token传递给>智能家庭（token可为空）。

## 蓝牙绑定或连接过程中，出现的错误码分别是什么含义
```Java
0：操作执行成功

-1：操作执行失败

-2：用户取消了操作

-3：参数非法

-4：手机不支持BLE蓝牙

-5：当前手机蓝牙关闭了

-6：手机蓝牙连接设备失败

-7：手机蓝牙给设备发送数据后，10s内没收到设备回复，超时失败

-10：Token不匹配

-11：数据发送太快，底层溢出

-12：设备pid或设备did不存在

-13：已经有一个蓝牙连接正在执行中，同一个mac地址不能同时连接多次

-14：该设备已被其他用户绑定

-15：蓝牙操作中出现未知异常

-16：设备已经被重置，没有绑定信息，需要用户解绑后重新绑定

-17：设备已经被绑定，如果要重新绑定，需要用户在APP解除绑定并且按设备的复位键清除绑定

-18：分享的钥匙已过期

-19：共享用户登录时没有获取到共享的Key

-20：绑定时验证设备签名失败

-21：Owner登录时验证设备签名失败

-22：Owner登录时设备返回失败

-23：共享用户登录时验证设备签名失败

-24：共享用户登录时设备返回失败

-25：共享用户登录时获取SharedKeyId失败

-26：Owner登录时绑定到服务端时失败

-27：连接设备过程中，Notify操作失败

-28：数据传输过程中，发送数据失败

-29：向服务端获取设备did失败

-30：向服务端绑定设备失败

-31：登录时验证设备返回的token失败

-32：连接连接过程中，收到连接断开的系统广播

-33：绑定的时候需要提示用户在设备输入配对码

-34：绑定时用户在设备输入的配对码失败

-35：绑定时用户在设备输入配对码超时

-36：安全芯片：绑定时获取固件版本号失败

-37：安全芯片：绑定时当前app不支持固件的版本，需要提示用户升级app

-38：安全芯片：从服务端同步到加密的LTMK，解密的时候pincode为空
```