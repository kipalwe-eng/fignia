1. Android Studio: New Project -> Empty Views Activity, язык Java, пакет com.example.owl.
2. Скопируйте папки res и java в app/src/main/.
3. В AndroidManifest.xml внутрь <application> добавьте:

<receiver android:name=".OwlWidget" android:exported="true">
    <intent-filter>
        <action android:name="android.appwidget.action.APPWIDGET_UPDATE"/>
    </intent-filter>
    <meta-data android:name="android.appwidget.provider"
        android:resource="@xml/owl_widget_info"/>
</receiver>

4. Соберите APK, установите, затем: долгое нажатие на рабочий стол -> Виджеты.
