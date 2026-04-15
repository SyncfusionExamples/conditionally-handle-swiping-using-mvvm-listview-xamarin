# How to conditionally handle the swiping using MVVM

This example demonstrates how to conditionally handle the swiping using MVVM in Xamarin.Forms ListView.

## Sample

```xaml
<syncfusion:SfListView x:Name="listView" ItemSpacing="1" AllowSwiping="True" AutoFitMode="Height" SelectionMode="None" ItemsSource="{Binding ContactsInfo}">
    <syncfusion:SfListView.Behaviors>
        <local:EventToCommandBehavior EventName="SwipeStarted" Command="{Binding SwipeStartedCommand}"/>
    </syncfusion:SfListView.Behaviors>
    <syncfusion:SfListView.ItemTemplate >
        <DataTemplate>
            <Grid x:Name="grid" BackgroundColor="{Binding BackgroundColor}">
                <Grid RowSpacing="0">
                    <Grid.ColumnDefinitions>
                        <ColumnDefinition Width="70" />
                        <ColumnDefinition Width="*" />
                    </Grid.ColumnDefinitions>
                    <Image Source="{Binding ContactImage}" VerticalOptions="Center" HorizontalOptions="Center" HeightRequest="50" WidthRequest="50"/>
                    <Grid Grid.Column="1" RowSpacing="1" VerticalOptions="Center">
                        <Label Text="{Binding ContactName}"/>
                        <Label Grid.Row="1" Grid.Column="0" Text="{Binding ContactNumber}"/>
                    </Grid>
                </Grid>
            </Grid>
        </DataTemplate>
    </syncfusion:SfListView.ItemTemplate>
    <syncfusion:SfListView.LeftSwipeTemplate>
        <DataTemplate>
            <Grid BackgroundColor="Black">
                <Label Text="Left Swipe" TextColor="White" FontAttributes="Bold" VerticalTextAlignment="Center" HorizontalTextAlignment="Center"/>
            </Grid>
        </DataTemplate>
    </syncfusion:SfListView.LeftSwipeTemplate>
    <syncfusion:SfListView.RightSwipeTemplate>
        <DataTemplate>
            <Grid BackgroundColor="Black">
                <Label Text="Right Swipe" TextColor="White" FontAttributes="Bold" VerticalTextAlignment="Center" HorizontalTextAlignment="Center"/>
                <Grid.GestureRecognizers>
                    <TapGestureRecognizer Command="{Binding Source={RelativeSource AncestorType={x:Type local:ContactsViewModel}}, Path=TakePhotoCommand}" CommandParameter="{x:Reference listView}"/>
                </Grid.GestureRecognizers>
            </Grid>
        </DataTemplate>
    </syncfusion:SfListView.RightSwipeTemplate>
</syncfusion:SfListView>
```

**[View document in Syncfusion Xamarin Knowledge base](https://www.syncfusion.com/kb/12267/how-to-conditionally-handle-the-swiping-using-mvvm-in-xamarin-forms-listview-sflistview)**

## Requirements to run the demo

* [Visual Studio 2017](https://visualstudio.microsoft.com/downloads/) or [Visual Studio for Mac](https://visualstudio.microsoft.com/vs/mac/)
* Xamarin add-ons for Visual Studio (available via the Visual Studio installer).

## Troubleshooting

### Path too long exception

If you are facing path too long exception when building this example project, close Visual Studio and rename the repository to short and build the project.
