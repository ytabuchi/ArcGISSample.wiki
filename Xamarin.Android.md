## NuGet

`Esri.ArcGISRuntime.Xamarin.Android`

## Properties/AssemblyInfo.cs

```csharp
// Permissions
[assembly: UsesPermission(Android.Manifest.Permission.AccessCoarseLocation)]
[assembly: UsesPermission(Android.Manifest.Permission.AccessFineLocation)]
[assembly: UsesFeature("android.hardware.location", Required = false)]
[assembly: UsesFeature("android.hardware.location.gps", Required = false)]
[assembly: UsesFeature("android.hardware.location.network", Required = false)]
```

## Map activity 作成と遷移

### MainActivity.cs

```csharp
var gotoMapActivityButton = FindViewById<Button>(Resource.Id.goto_display_map_activity_button);
gotoMapActivityButton.Click += GotoMapActivityButton_Click;
```

```csharp
private void GotoMapActivityButton_Click(object sender, System.EventArgs e)
{
    var intent = new Intent(this, typeof(DisplayMapActivity));
    StartActivity(intent);
}
```

### Resources/layout/activity_main.xml

```xml
<Button
    android:id="@+id/goto_display_map_activity_button"
    android:text="@string/button_goto_display_map_activity"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"/>
```

### Resources/values/string.xml

```xml
<string name="button_goto_display_map_activity">Go to map</string>
```



## Map Activity 編集

### Resources/values/string.xml

```xml
<string name="button_location_start">Location Start</string>
<string name="button_location_stop">Location Stop</string>
```

### Resources/layout/activity_display_map.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="match_parent">
    <Button
        android:id="@+id/locationStartButton"
        android:layout_marginLeft="4dp"
        android:layout_marginBottom="4dp"
        android:text="@string/button_location_start"
        android:textColor="@android:color/black"
        android:backgroundTint="@android:color/darker_gray"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_alignParentBottom="true"/>
    <Button
        android:id="@+id/locationStopButton"
        android:layout_marginLeft="4dp"
        android:layout_marginBottom="4dp"
        android:text="@string/button_location_stop"
        android:textColor="@android:color/black"
        android:backgroundTint="@android:color/darker_gray"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_above="@id/locationStartButton"/>
    <Esri.ArcGISRuntime.UI.Controls.MapView
        android:id="@+id/myMapView"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:visibility="visible" />
</RelativeLayout>
```

### DisplayMapActivity.cs

```csharp
// Hold a reference to the map view
private MapView _myMapView;
private Button _locationStartButton;
private Button _locationStopButton;
```

```csharp
// Xamarin.Essentials の初期化
Xamarin.Essentials.Platform.Init(this, savedInstanceState);
// ArcGIS API Key 指定
ArcGISRuntimeEnvironment.ApiKey = Secrets.ARCGIS_AKIKEY;

// Create your application here
CreateLayout();
Initialize();
```

```csharp
private void Initialize()
{
    // Create new Map with basemap and an initial location
    _myMapView.Map = new Map(BasemapStyle.ArcGISStreets);
    _myMapView.Map.InitialViewpoint = new Viewpoint(
        latitude: 35.62873846060738,
        longitude: 139.73917311807074,
        scale: 5000);

    _myMapView.LocationDisplay.AutoPanMode = LocationDisplayAutoPanMode.Recenter;
}
```

```csharp
private void CreateLayout()
{
    /* コードで作成する場合
    // Create a new vertical layout for the app
    LinearLayout layout = new LinearLayout(this) { Orientation = Orientation.Vertical };

    // Add the map view to the layout
    _myMapView = new MapView(this);
    layout.AddView(_myMapView);

    // Show the layout in the app
    SetContentView(layout);
    */

    // /* レイアウトファイルを使う場合
    SetContentView(Resource.Layout.activity_display_map);

    _myMapView = FindViewById<MapView>(Resource.Id.myMapView);
    _locationStartButton = FindViewById<Button>(Resource.Id.locationStartButton);
    _locationStartButton.Click += _locationStartButton_Click;
    _locationStopButton = FindViewById<Button>(Resource.Id.locationStopButton);
    _locationStopButton.Click += _locationStopButton_Click;
}
```

```csharp
private async void _locationStartButton_Click(object sender, EventArgs e)
{
    _myMapView.LocationDisplay.IsEnabled = false;

    var locationPermissionStatus = await CheckAndRequestLocationPermission();

    if (locationPermissionStatus != PermissionStatus.Granted)
    {
        // Permission が許可されていない
        return;
    }
            
    _myMapView.LocationDisplay.IsEnabled = true;
    await _myMapView.LocationDisplay.DataSource.StartAsync();
}
```

```csharp
private async void _locationStopButton_Click(object sender, EventArgs e)
{
    _myMapView.LocationDisplay.IsEnabled = false;
    await _myMapView?.LocationDisplay?.DataSource?.StopAsync();
}
```

```csharp
/// <summary>
/// Xamarin.Essentials で Location の Permission を確認、取得するメソッド
/// </summary>
/// <returns></returns>
public async Task<PermissionStatus> CheckAndRequestLocationPermission()
{
    var status = await Permissions.CheckStatusAsync<Permissions.LocationWhenInUse>();

    if (status == PermissionStatus.Granted)
        return status;

    if (status == PermissionStatus.Denied && DeviceInfo.Platform == DevicePlatform.iOS)
    {
        // Prompt the user to turn on in settings
        // On iOS once a permission has been denied it may not be requested again from the application
        return status;
    }

    if (Permissions.ShouldShowRationale<Permissions.LocationWhenInUse>())
    {
        // Prompt the user with additional information as to why the permission is needed
    }

    status = await Permissions.RequestAsync<Permissions.LocationWhenInUse>();

    return status;
}
```

```csharp
/// <summary>
/// Xamarin.Essentials でパーミッションリクエストの結果を受け取るメソッド
/// </summary>
/// <param name="requestCode"></param>
/// <param name="permissions"></param>
/// <param name="grantResults"></param>
public override void OnRequestPermissionsResult(int requestCode, string[] permissions, Android.Content.PM.Permission[] grantResults)
{
    Xamarin.Essentials.Platform.OnRequestPermissionsResult(requestCode, permissions, grantResults);

    base.OnRequestPermissionsResult(requestCode, permissions, grantResults);
}
```






