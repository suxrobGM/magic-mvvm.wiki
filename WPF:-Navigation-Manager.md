## Basic Region Navigation
Navigation within a region means that a new view is to be displayed within that region. The view to be displayed is identified via a URI, which, by default, refers to the name of the view to be created. You can programmatically initiate navigation using the `RequestNavigate` method defined by the `INavigateManager` interface. Region is any type view objects such as Page, UserControl.

The interface of the `INavigationManager`
```csharp
public interface INavigationManager
{
    INavigationManager RegisterRegionWithView(string regionName, object viewInstance);
    INavigationManager RegisterView<TView>(string viewName);
    void RequestNavigate(string regionName, string viewName, Action navigationCallback, INavigationParameters navigationParameters);
}
```

Define name of the region then register to navigation manager.

Below sample code demonstrates how to make navigation between pages inside frame object. First of all, we define name of the frame "mainFrame" as a region name then we will register region into navigation manager.
```xaml
<Window x:Class="AppNavigation.Views.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:local="clr-namespace:AppNavigation"
        mc:Ignorable="d"
        Title="App with navigation"
        Height="450"
        Width="800">
    <StackPanel>
        <Frame x:Name="mainFrame"
               NavigationUIVisibility="Hidden"
               Height="350">
       </Frame>
   </StackPanel>
</Window>
```

Register region into `INavigationManager`
```csharp
public partial class MainWindow : Window
{
    public MainWindow()
    {
        // Bind view model to DataContext
        DataContext = App.Container.Resolve<MainWindowViewModel>();

        // Initialize visual components
        InitializeComponent();

        // Resolve navigation manager from static instance of the container.
        var navigationManager = App.Container.Resolve<INavigationManager>();

        // Register region with unique name and its view instance.
        navigationManager.RegisterRegionWithView("MainRegion", this.mainFrame);

        // Navigate to page "PageA" inside region "MainRegion" (frame object)
        navigationManager.RequestNavigate("MainRegion", "PageA");
    }
}
```