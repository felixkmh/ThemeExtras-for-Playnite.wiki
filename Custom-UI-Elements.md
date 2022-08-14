## Controls Overview

Available custom elements:

* [`ThemeExtras_UserRating`](#User-Rating)
* [`ThemeExtras_CommunityRating`](#Star-Ratings)
* [`ThemeExtras_CriticRating`](#Star-Ratings)
* [`ThemeExtras_SettableHidden`](#Star-Ratings)
* [`ThemeExtras_SettableFavorite`](#Favorite)
* [`ThemeExtras_SettableUserScore`](#User-Rating)
* [`ThemeExtras_SettableCompletionStatus`](#Completion-Status)
* [`ThemeExtras_CompletionStatusComboBox`](#Drop-in-Completion-Status-control)
* [`ThemeExtras_Banner`](#Banners)
* [`ThemeExtras_Links`](#Links)

## Star Ratings
![grafik](https://user-images.githubusercontent.com/24227002/184522083-5c229b4d-c9f2-47f9-9713-cb6ad837f6c6.png)

Only `ThemeExtras_UserRating` is interactive.

Example:
```xml
<StackPanel Visibility="{PluginStatus Plugin=felixkmh_Extras_Plugin, Status=Installed}">
    <StackPanel.Resources>
        <SolidColorBrush x:Key="Extras_FilledStarBrush" Color="White"/>
        <SolidColorBrush x:Key="Extras_EmptyStarBrush" Color="White" Opacity="0.5"/>
    </StackPanel.Resources>
    <ContentControl x:Name="ThemeExtras_UserRating" Visibility="{Binding UserScoreVisibility}"/>
    <ContentControl x:Name="ThemeExtras_CriticRating" Visibility="{Binding CriticScoreVisibility}"/>
    <ContentControl x:Name="ThemeExtras_CommunityRating" Visibility="{Binding CommunityScoreVisibility}"/>
</StackPanel>
```

## Banners
![grafik](https://user-images.githubusercontent.com/24227002/184522125-7d7c5077-b3b1-473a-92ca-d9412b427407.png)


Example:
```xml
<ContentControl x:Name="ThemeExtras_Banner"
                Visibility="{PluginStatus Plugin=felixkmh_Extras_Plugin, Status=Installed}"
                RenderOptions.BitmapScalingMode="Fant"/>
```

## Links
![grafik](https://user-images.githubusercontent.com/24227002/184522110-fd46d8ff-3a2f-455a-b9e5-b6a35552dd19.png)


`ThemeExtras_Links` contains a `ItemsControl` that can styled by providing an implicit style as a resource of the `ContentControl`. The `ItemsSource` is bound to a `List<LinkExt>`. `LinkExt` extends `Link` by the `Icon` property and the `OpenLinkCommand`. 

Example:
```xml
<ContentControl x:Name="ThemeExtras_Links"
                Visibility="{PluginStatus Plugin=felixkmh_Extras_Plugin, Status=Installed}">
    <ContentControl.Resources>
        <Style TargetType="ItemsControl">
            <Setter Property="ItemTemplate">
                <Setter.Value>
                    <DataTemplate>
                        <DockPanel Margin="5">
                            <Viewbox DockPanel.Dock="Left" Margin="0,0,5,0" Width="18" Height="18">
                                <ContentControl>
                                    <ContentControl.Content>
                                        <Binding Path="Icon">
                                            <Binding.TargetNullValue>
                                                <TextBlock Text="&#xEF71;" 
                                                           Style="{DynamicResource BaseTextBlockStyle}" 
                                                           FontFamily="{StaticResource FontIcoFont}"/>
                                            </Binding.TargetNullValue>
                                        </Binding>
                                    </ContentControl.Content>
                                </ContentControl>
                            </Viewbox>
                            <TextBlock DockPanel.Dock="Left" 
                                       VerticalAlignment="Center" 
                                       TextTrimming="CharacterEllipsis"
                                       ToolTip="{Binding Url}">
                                <Hyperlink Command="{Binding OpenLinkCommand}">
                                    <Run Text="{Binding Name}"/>
                                </Hyperlink>    
                            </TextBlock>
                        </DockPanel>
                    </DataTemplate>
                </Setter.Value>
            </Setter>
        </Style>
    </ContentControl.Resources>
</ContentControl>
```

## Drop-in Completion Status control

An already styled `ComboBox` with animations. Contribution by [Jhanlon95](https://github.com/Jhanlon95).

Example:
```xml
<ContentControl x:Name="ThemeExtras_CompletionStatusComboBox"/>
```

## Settable Properties

Settable properties allow to change certain game properties and update the game accordingly such that the change persists.
The `ContentControl`s only contain an empty `UserControl` with a special `DataContext`. Every `DataContext` of such a `UserControl` has the `Value` property that can be bound in `TwoWay`-mode to allow changing it. 

Examples:
### User Rating
```xml
<ContentControl x:Name="ThemeExtras_SettableUserScore"
                Visibility="{PluginStatus Plugin=felixkmh_Extras_Plugin, Status=Installed}">
    <ContentControl.Resources>
        <Style TargetType="{x:Type UserControl}">
            <Setter Property="Content">
                <Setter.Value>
                    <NullIntNumericBox Width="30" TextAlignment="Center" 
                                       Text="{Binding Value, UpdateSourceTrigger=LostFocus}"
                                       Tag="{Binding Game.UserScoreRating}"
                                       FontSize="{DynamicResource FontSizeLarge}"
                                       FontWeight="SemiBold" VerticalAlignment="Center"
                                       MinValue="0" MaxValue="100"/>
                </Setter.Value>
            </Setter>
        </Style>
    </ContentControl.Resources>
</ContentControl>
```
### Favorite
![grafik](https://user-images.githubusercontent.com/24227002/184537723-1679cb48-1bcc-4bee-9a2f-eda12d56a07e.png)

```xml
<ContentControl x:Name="ThemeExtras_SettableFavorite"
                Visibility="{PluginStatus Plugin=felixkmh_Extras_Plugin, Status=Installed}">
    <ContentControl.Resources>
        <Style TargetType="UserControl">
            <Setter Property="Content">
                <Setter.Value>
                    <CheckBox IsChecked="{Binding Value}">
                        <CheckBox.Template>
                            <ControlTemplate TargetType="CheckBox">
                                <Viewbox>
                                    <Grid>
                                        <TextBlock Text="&#xF000;" 
                                                    FontFamily="{StaticResource FontIcoFont}" 
                                                    Opacity="{TemplateBinding IsChecked, Converter={StaticResource OpacityBoolConverter}}"/>
                                    </Grid>
                                </Viewbox>
                            </ControlTemplate>
                        </CheckBox.Template>
                    </CheckBox>
                </Setter.Value>
            </Setter>
        </Style>
    </ContentControl.Resources>
</ContentControl>
```
### Hidden
![grafik](https://user-images.githubusercontent.com/24227002/184537751-ce43c12e-3670-4b6a-b934-d968abb53e58.png)

```xml
<ContentControl x:Name="ThemeExtras_SettableHidden"
                Visibility="{PluginStatus Plugin=felixkmh_Extras_Plugin, Status=Installed}">
    <ContentControl.Resources>
        <Style TargetType="UserControl">
            <Setter Property="Content">
                <Setter.Value>
                    <CheckBox IsChecked="{Binding Value}">
                        <CheckBox.Template>
                            <ControlTemplate TargetType="CheckBox">
                                <Viewbox>
                                    <Grid>
                                        <TextBlock Text="&#xEF24;" FontFamily="{StaticResource FontIcoFont}" 
                                                    Visibility="{TemplateBinding IsChecked, Converter={StaticResource InvertedBooleanToVisibilityConverter}}"/>
                                        <TextBlock Text="&#xEF22;" FontFamily="{StaticResource FontIcoFont}" 
                                                    Visibility="{TemplateBinding IsChecked, Converter={StaticResource BooleanToVisibilityConverter}}"/>
                                    </Grid>
                                </Viewbox>
                            </ControlTemplate>
                        </CheckBox.Template>
                    </CheckBox>
                </Setter.Value>
            </Setter>
        </Style>
    </ContentControl.Resources>
</ContentControl>
```
### Completion Status
![grafik](https://user-images.githubusercontent.com/24227002/184537763-ba8dfac2-ad72-4b48-b56e-db5fb895d001.png)

The `DataContext` for this control also has the `CompletionStatusOptions` properties which is an `ObservableCollection<CompletionStatus>` which contains all available completion statuses.

```xml
<ContentControl Margin="0,6,0,0"
                Visibility="{PluginStatus Plugin=felixkmh_Extras_Plugin, Status=Installed}"
                HorizontalAlignment="Left"
                Height="40"
                Padding="5"
                x:Name="ThemeExtras_SettableCompletionStatus"
                Visibility="{PluginStatus Plugin=felixkmh_Extras_Plugin, Status=Installed}">
    <ContentControl.Resources>
        <Style TargetType="UserControl">
            <Setter Property="Content">
                <Setter.Value>
                    <StackPanel Orientation="Horizontal">
                        <Grid>
                            <Viewbox>
                                <TextBlock Text="&#xEED8;" FontFamily="{StaticResource FontIcoFont}" 
                                            Style="{StaticResource BaseTextBlockStyle}" HorizontalAlignment="Center"
                            VerticalAlignment="Center"/>
                            </Viewbox>
                        </Grid>
                        <Border Padding="5,0" 
                                Background="Transparent">
                            <ComboBox ItemsSource="{Binding CompletionStatusOptions}" SelectedItem="{Binding Value}">
                                <ComboBox.ItemTemplate>
                                    <DataTemplate DataType="{x:Type CompletionStatus}">
                                        <TextBlock Text="{Binding Name}"/>
                                    </DataTemplate>
                                </ComboBox.ItemTemplate>
                            </ComboBox>
                        </Border>
                    </StackPanel>
                </Setter.Value>
            </Setter>
        </Style>
    </ContentControl.Resources>
</ContentControl>
```
