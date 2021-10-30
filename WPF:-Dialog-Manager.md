## Dialog view
Dialog view is a simple **UserControl** that can be designed anyway you please. The only requirement it has a ViewModel that implements `IDialogAware` set as it's DataContext.

The sample view `DialogA.xaml` as shown below.
```xaml
<UserControl x:Class="AppDialogs.Views.Dialogs.DialogA"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
             xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
             mc:Ignorable="d"
             Height="200"
             Width="400">
    <Grid>
        <TextBlock HorizontalAlignment="Center"
                   VerticalAlignment="Center"
                   TextWrapping="Wrap"
                   Text="Modal dialog A content">
        </TextBlock>
    </Grid>
</UserControl>
```

## Dialog ViewModel
Next you need a ViewModel that implements `IDialogAware` which is defined as follows

```csharp
public interface IDialogAware
{
   /// <summary>
   /// The title of the dialog that will show in the hostWindow title bar.
   /// </summary>
   string Title { get; }

   /// <summary>
   /// Instructs the IDialogHostWindow to close the dialog.
   /// </summary>
   event Action<IDialogResult> RequestClose;

   /// <summary>
   /// Determines if the dialog can be closed.
   /// </summary>
   /// <returns>If <c>true</c> the dialog can be closed. If <c>false</c> the dialog will not close.</returns>
   bool CanCloseDialog();

   /// <summary>
   /// Called when the dialog is closed.
   /// </summary>
   void OnDialogClosed();

   /// <summary>
   /// Called when the dialog is opened.
   /// </summary>
   /// <param name="parameters">The parameters passed to the dialog.</param>
   void OnDialogOpened(IDialogParameters parameters);
}
```

The sample ViewModel for the view `DialogA.xaml`
```csharp
public class DialogAViewModel : BindableBase, IDialogAware
{
    public DialogAViewModel()
    {
        Title = "Dialog A";
    }
    
    public string Title { get; protected set;}

    public event Action<IDialogResult> RequestClose;
    
    protected virtual void CloseDialog(IDialogResult dialogResult = null)
    {
        RequestClose?.Invoke(dialogResult ?? new DialogResult());
    }

    public virtual bool CanCloseDialog() => true;

    public virtual void OnDialogClosed() { }

    public virtual void OnDialogOpened(IDialogParameters parameters) { }
}
```

## Wire ViewModel to Dialog View
Bind object of the ViewModel to the property `DataContext` of the view. It is important to keep parameterless constructor because view objects will be instantiated internally using `Activator.CreateInstance(viewType)`.

The sample code demonstrates how to bind ViewModel to dialog view.
```csharp
// DialogA.xaml.cs file
public partial class DialogA : UserControl
{
    // It is important to keep parameterless constructor of view object, if you use IoC container.
    // This restriction applicable only for view objects.
    public DialogA()
    {
        // Resolve ViewModel object from static instance of the container.
        DataContext = App.Container.Resolve<DialogAViewModel>();
        InitializeComponent();
    }
}
```
