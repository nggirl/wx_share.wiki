# B端测试结果

标签： ngdresser

---

1. “登录”按钮文字错误（不应该写成“登陆”），详见[登入界面中，「登录」和「登陆」哪个正确？](http://www.zhihu.com/question/19570377)
2. 作品-编辑-删除内容图片-保存-（闪退）

    ```
    java.lang.IndexOutOfBoundsException: Invalid index 2, size is 2
E/MtaSDK  (30690): 	at java.util.ArrayList.throwIndexOutOfBoundsException(ArrayList.java:255)
E/MtaSDK  (30690): 	at java.util.ArrayList.get(ArrayList.java:308)
E/MtaSDK  (30690): 	at cn.com.nggirl.ngdresser.works.WorkDetailsActivity$NewsHanderImageAdapter.destroyItem(WorkDetailsActivity.java:947)
E/MtaSDK  (30690): 	at android.support.v4.view.ViewPager.setAdapter(ViewPager.java:413)
E/MtaSDK  (30690): 	at cn.com.nggirl.ngdresser.works.WorkDetailsActivity.initContentPhoto(WorkDetailsActivity.java:553)
E/MtaSDK  (30690): 	at cn.com.nggirl.ngdresser.works.WorkDetailsActivity.apiOnSuccess(WorkDetailsActivity.java:398)
E/MtaSDK  (30690): 	at cn.com.nggirl.ngdresser.network.NetworkRequest$1.onSuccess(NetworkRequest.java:57)
E/MtaSDK  (30690): 	at cn.com.nggirl.ngdresser.network.NetworkRequest$1.onSuccess(NetworkRequest.java:1)
E/MtaSDK  (30690): 	at net.tsz.afinal.http.HttpHandler.onProgressUpdate(HttpHandler.java:154)
E/MtaSDK  (30690): 	at net.tsz.afinal.core.AsyncTask$InternalHandler.handleMessage(AsyncTask.java:503)
E/MtaSDK  (30690): 	at android.os.Handler.dispatchMessage(Handler.java:102)
E/MtaSDK  (30690): 	at android.os.Looper.loop(Looper.java:135)
E/MtaSDK  (30690): 	at android.app.ActivityThread.main(ActivityThread.java:5254)
E/MtaSDK  (30690): 	at java.lang.reflect.Method.invoke(Native Method)
E/MtaSDK  (30690): 	at java.lang.reflect.Method.invoke(Method.java:372)
E/MtaSDK  (30690): 	at com.android.internal.os.ZygoteInit$MethodAndArgsCaller.run(ZygoteInit.java:903)
E/MtaSDK  (30690): 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:698)
E/AndroidRuntime(30690): FATAL EXCEPTION: main
E/AndroidRuntime(30690): Process: cn.com.nggirl.ngdresser, PID: 30690
E/AndroidRuntime(30690): java.lang.IndexOutOfBoundsException: Invalid index 2, size is 2
E/AndroidRuntime(30690): 	at java.util.ArrayList.throwIndexOutOfBoundsException(ArrayList.java:255)
E/AndroidRuntime(30690): 	at java.util.ArrayList.get(ArrayList.java:308)
E/AndroidRuntime(30690): 	at cn.com.nggirl.ngdresser.works.WorkDetailsActivity$NewsHanderImageAdapter.destroyItem(WorkDetailsActivity.java:947)
E/AndroidRuntime(30690): 	at android.support.v4.view.ViewPager.setAdapter(ViewPager.java:413)
E/AndroidRuntime(30690): 	at cn.com.nggirl.ngdresser.works.WorkDetailsActivity.initContentPhoto(WorkDetailsActivity.java:553)
E/AndroidRuntime(30690): 	at cn.com.nggirl.ngdresser.works.WorkDetailsActivity.apiOnSuccess(WorkDetailsActivity.java:398)
E/AndroidRuntime(30690): 	at cn.com.nggirl.ngdresser.network.NetworkRequest$1.onSuccess(NetworkRequest.java:57)
E/AndroidRuntime(30690): 	at cn.com.nggirl.ngdresser.network.NetworkRequest$1.onSuccess(NetworkRequest.java:1)
E/AndroidRuntime(30690): 	at net.tsz.afinal.http.HttpHandler.onProgressUpdate(HttpHandler.java:154)
E/AndroidRuntime(30690): 	at net.tsz.afinal.core.AsyncTask$InternalHandler.handleMessage(AsyncTask.java:503)
E/AndroidRuntime(30690): 	at android.os.Handler.dispatchMessage(Handler.java:102)
E/AndroidRuntime(30690): 	at android.os.Looper.loop(Looper.java:135)
E/AndroidRuntime(30690): 	at android.app.ActivityThread.main(ActivityThread.java:5254)
E/AndroidRuntime(30690): 	at java.lang.reflect.Method.invoke(Native Method)
E/AndroidRuntime(30690): 	at java.lang.reflect.Method.invoke(Method.java:372)
E/AndroidRuntime(30690): 	at com.android.internal.os.ZygoteInit$MethodAndArgsCaller.run(ZygoteInit.java:903)
E/AndroidRuntime(30690): 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:698)
E/WifiStateMachine(  810): WifiStateMachine CMD_START_SCAN source -2 txSuccessRate=25.50 rxSuccessRate=33.32 targetRoamBSSID=any RSSI=-40
```
3. 作品详情-分享-微信好友，虽然可以成功分享，但是分享后的链接无法打开。如果选择 分享-朋友圈，则没有任何反应
4. 我的-修改化妆师信息-头像-相机，虽然可以调取相机拍照，但是无法成功上传拍到的头像
5. 我的-修改化妆师信息-头像-相册，每次都提示 “你的网络好像不给力哦”，而且一直显示加载进度条（其实网络很好），bug是，即便没有真正地上传图片，也提示“修改成功”，这样会误导用户
6. 我的-修改化妆师信息-头像-相册，更换头像后，点击“提交审核”按钮后，提出提示框“修改成功”，之后没有任何反应，还是停留在原先的界面，并没有跳转
7. 更改身份证图片时，闪退

 ```
     java.lang.RuntimeException: Failure delivering result ResultInfo{who=null, request=4003, result=0, data=null} to activity {cn.com.nggirl.ngdresser/cn.com.nggirl.ngdresser.me.UserInfoActivity}: java.lang.NullPointerException: Attempt to invoke virtual method 'java.lang.String java.io.File.getPath()' on a null object reference
    E/AndroidRuntime( 6895): 	at android.app.ActivityThread.deliverResults(ActivityThread.java:3574)
    E/AndroidRuntime( 6895): 	at android.app.ActivityThread.handleSendResult(ActivityThread.java:3617)
    E/AndroidRuntime( 6895): 	at android.app.ActivityThread.access$1300(ActivityThread.java:151)
    E/AndroidRuntime( 6895): 	at android.app.ActivityThread$H.handleMessage(ActivityThread.java:1352)
    E/AndroidRuntime( 6895): 	at android.os.Handler.dispatchMessage(Handler.java:102)
    E/AndroidRuntime( 6895): 	at android.os.Looper.loop(Looper.java:135)
    E/AndroidRuntime( 6895): 	at android.app.ActivityThread.main(ActivityThread.java:5254)
    E/AndroidRuntime( 6895): 	at java.lang.reflect.Method.invoke(Native Method)
    E/AndroidRuntime( 6895): 	at java.lang.reflect.Method.invoke(Method.java:372)
    E/AndroidRuntime( 6895): 	at com.android.internal.os.ZygoteInit$MethodAndArgsCaller.run(ZygoteInit.java:903)
    E/AndroidRuntime( 6895): 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:698)
    E/AndroidRuntime( 6895): Caused by: java.lang.NullPointerException: Attempt to invoke virtual method 'java.lang.String java.io.File.getPath()' on a null object reference
    E/AndroidRuntime( 6895): 	at cn.com.nggirl.ngdresser.me.UserInfoActivity.upFrontIdCardToService(UserInfoActivity.java:338)
    E/AndroidRuntime( 6895): 	at cn.com.nggirl.ngdresser.me.UserInfoActivity.onActivityResult(UserInfoActivity.java:567)
    E/AndroidRuntime( 6895): 	at android.app.Activity.dispatchActivityResult(Activity.java:6192)
    E/AndroidRuntime( 6895): 	at android.app.ActivityThread.deliverResults(ActivityThread.java:3570)
    ```

8. 网络慢时，发布作品页面，加载进度条一直在加载，不会消失。




