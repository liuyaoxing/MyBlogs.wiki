## Material Design
Google推出了Material Design，来统一Google各平台上的用户体验。通过技术手段，使用户界面更简洁、易懂和直观，这项统一化举措旨在提升整体的用户体验。

这也是我升级到SDK Platform v21的主要原因。Google也提供Android Support Library来保证高版本sdk开发的向下兼容性。

## Hello Material
打开Eclipse，File > New > Android Application Project，输入Application Name:MeterialTheme,选择Minimum Required SDK：API 21：Android 4.X，选择Target SDK为：API 21：Android 4.X，其他默认就行，纯粹为了体验Android 5.0的Meterial 主题。

工程结构：<p>
![MeterialTheme_explorer.png](https://github.com/liuyaoxing/Android-Blogs/raw/master/wiki002/MeterialTheme_explorer.png)

打开styles.xml文件，讲AppBaseTheme的节点parent属性修改为：android:Theme.Material.Light

activity_main.xml：
```
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:paddingBottom="@dimen/activity_vertical_margin"
    android:paddingLeft="@dimen/activity_horizontal_margin"
    android:paddingRight="@dimen/activity_horizontal_margin"
    android:paddingTop="@dimen/activity_vertical_margin"
    tools:context="com.example.materialtheme.MainActivity" >

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/hello_world" />

</RelativeLayout>
```

styles.xml：
```
<resources>
    <style name="AppBaseTheme" parent="android:Theme.Material.Light"></style>
    <style name="AppTheme" parent="@style/AppBaseTheme">
        <!-- Main theme colors -->
        <!-- your app branding color for the app bar -->
        <item name="android:colorPrimary">#6959CD</item>
        <!-- darker variant for the status bar and contextual app bars -->
        <item name="android:colorPrimaryDark">#DAA520</item>
        <!-- theme UI controls like checkboxes and text fields -->
        <item name="android:colorAccent">#EEAD0E</item>
    </style>
</resources>
```

## 运行结果
![MeterialTheme_explorer.png](https://github.com/liuyaoxing/Android-Blogs/raw/master/wiki002/MaterialTheme_Result.png)

用了x86的模拟器也是慢的要死，真建议买一台真机用数据线连接测试。
看看这日志，简直是龟速：
```
[2016-04-16 16:54:03 - MaterialTheme] ------------------------------
[2016-04-16 16:54:03 - MaterialTheme] Android Launch!
[2016-04-16 16:54:03 - MaterialTheme] adb is running normally.
[2016-04-16 16:54:03 - MaterialTheme] Performing com.example.materialtheme.MainActivity activity launch
[2016-04-16 16:54:03 - MaterialTheme] Automatic Target Mode: Preferred AVD 'x86And5' is not available. Launching new emulator.
[2016-04-16 16:54:03 - MaterialTheme] Launching a new emulator with Virtual Device 'x86And5'
[2016-04-16 16:56:02 - Emulator] emulator: device fd:468
[2016-04-16 16:56:02 - Emulator] 
[2016-04-16 16:56:02 - Emulator] HAXM is working and emulator runs in fast virt mode
[2016-04-16 16:56:17 - Emulator] emulator: emulator window was out of view and was recentered
[2016-04-16 16:56:17 - Emulator] 
[2016-04-16 16:56:17 - MaterialTheme] New emulator found: emulator-5554
[2016-04-16 16:56:17 - MaterialTheme] Waiting for HOME ('android.process.acore') to be launched...
[2016-04-16 16:56:18 - Emulator] emulator: UpdateChecker: skipped version check
[2016-04-16 17:02:16 - MaterialTheme] HOME is up on device 'emulator-5554'
[2016-04-16 17:02:16 - MaterialTheme] Uploading MaterialTheme.apk onto device 'emulator-5554'
[2016-04-16 17:02:17 - MaterialTheme] Installing MaterialTheme.apk...
```
