## NuGet

`Esri.ArcGISRuntime.Xamarin.Forms`

## Android Project

```csharp
// Permissions
[assembly: UsesPermission(Android.Manifest.Permission.AccessCoarseLocation)]
[assembly: UsesPermission(Android.Manifest.Permission.AccessFineLocation)]
[assembly: UsesFeature("android.hardware.location", Required = false)]
[assembly: UsesFeature("android.hardware.location.gps", Required = false)]
[assembly: UsesFeature("android.hardware.location.network", Required = false)]
```


## Forms Project


### App.xaml.cs

```csharp
MainPage = new NavigationPage(new MainPage());
```

### Views/MainPage.xaml

```xml
<Button Clicked="Button_Clicked" Text="Go to map" />
```

### Views/MainPage.xaml.cs

```csharp
private async void Button_Clicked(object sender, EventArgs e)
{
    await Navigation.PushAsync(new DisplayMapPage());
}
```


### Views/DisplayMapPage.xaml

```xml
<?xml version="1.0" encoding="utf-8" ?>
<ContentPage x:Class="ArcGISXamarinForms.Views.DisplayMapPage"
             xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:esriUI="clr-namespace:Esri.ArcGISRuntime.Xamarin.Forms;assembly=Esri.ArcGISRuntime.Xamarin.Forms"
             Title="DisplayMapPage">
    <Grid>
        <Grid.RowDefinitions>
            <RowDefinition Height="auto" />
            <RowDefinition Height="*" />
        </Grid.RowDefinitions>
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="*" />
            <ColumnDefinition Width="*" />
        </Grid.ColumnDefinitions>
        <Button x:Name="StopButton"
                Grid.Column="0"
                Grid.Row="0"
                Clicked="OnStopClicked"
                Text="Stop" />
        <Button x:Name="StartButton"
                Grid.Column="1"
                Grid.Row="0"
                Clicked="OnStartClicked"
                Text="Start" />
        <esriUI:MapView x:Name="MyMapView"
                        Grid.ColumnSpan="2"
                        Grid.Row="1" />
    </Grid>
</ContentPage>
```



### Views/DisplayMapPage.xaml.cs

```csharp
Initialize();
```

```csharp
private void Initialize()
{
    ArcGISRuntimeEnvironment.ApiKey = Secrets.ARCGIS_AKIKEY;

    // Create new Map with basemap.
    var myMap = new Map(BasemapStyle.ArcGISStreets);
    // Assign the map to the MapView.
    MyMapView.Map = myMap;
    MyMapView.Map.InitialViewpoint = new Viewpoint(
        latitude: 35.62873846060738,
        longitude: 139.73917311807074,
        scale: 5000);
}
```

```csharp
private void OnStopClicked(object sender, EventArgs e)
{
    MyMapView.LocationDisplay.IsEnabled = false;
}
```

```csharp
private async void OnStartClicked(object sender, EventArgs e)
{
    var locationPermissionStatus = await CheckAndRequestLocationPermission();

    if (locationPermissionStatus != PermissionStatus.Granted)
    {
        // Permission が許可されていない
        return;
    }

    MyMapView.LocationDisplay.AutoPanMode = LocationDisplayAutoPanMode.Recenter;
    await MyMapView.LocationDisplay.DataSource.StartAsync();
    MyMapView.LocationDisplay.IsEnabled = true;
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

```

```csharp

```




