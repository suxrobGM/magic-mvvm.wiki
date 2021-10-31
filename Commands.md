## ICommand

In addition to providing access to the data to be displayed or edited in the view, the ViewModel will likely define one or more actions or operations that can be performed by the user. Actions or operations that the user can perform through the UI are typically defined as commands. Commands provide a convenient way to represent actions or operations that can be easily bound to controls in the UI. They encapsulate the actual code that implements the action or operation and help to keep it decoupled from its actual visual representation in the view.

Commands can be visually represented and invoked in many different ways by the user as they interact with the view. In most cases, they are invoked as a result of a mouse click, but they can also be invoked as a result of shortcut key presses, touch gestures, or any other input events. Controls in the view are data bound to the ViewModels's commands so that the user can invoke them using whatever input event or gesture the control defines. Interaction between the UI controls in the view and the command can be two-way. In this case, the command can be invoked as the user interacts with the UI, and the UI can be automatically enabled or disabled as the underlying command becomes enabled or disabled.

The ViewModel can implement commands as a **Command Object** (an object that implements the `ICommand` interface). The view's interaction with the command can be defined declaratively without requiring complex event handling code in the view's code-behind file. For example, certain controls inherently support commands and provide a `Command` property that can be data bound to an `ICommand` object provided by the ViewModel. In other cases, a command behavior can be used to associate a control with a command method or command object provided by the ViewModel.

## DelegateCommand
Implementing the `ICommand` interface is straightforward. Library provides the `DelegateCommand` implementation of this interface that you can readily use in your applications.

The `DelegateCommand` class encapsulates two delegates that each reference a method implemented within your ViewModel class. It implements the `ICommand` interface's `Execute` and `CanExecute` methods by invoking these delegates. You specify the delegates to your ViewModel methods in the `DelegateCommand` class constructor. For example, the following code example shows how a `DelegateCommand` instance, which represents a Submit command, is constructed by specifying delegates to the OnSubmit and CanSubmit ViewModel methods. The command is then exposed to the view via a read-only property that returns a reference to the `DelegateCommand`.

```csharp
public class PageAViewModel : BindableBase
{
    public PageAViewModel()
    {
        SubmitCommand = new DelegateCommand<string>(Submit, CanSubmit);
    }

    public DelegateCommand SubmitCommand { get; }

    private void Submit(string parameter) {}
    private bool CanSubmit(object parameter) => true;
}
```

## Raising Change Notifications
The ViewModel often needs to indicate a change in the command's `CanExecute` status so that any controls in the UI that are bound to the command will update their enabled status to reflect the availability of the bound command. The `DelegateCommand` provides several ways to send these notifications to the UI.

### RaiseCanExecuteChanged
Use the `RaiseCanExecuteChanged` method whenever you need to manually update the state of the bound UI elements. For example, when the `IsEnabled` property values changes, we are calling `RaiseCanExecuteChanged` in the setter of the property to notify the UI of state changes.

```csharp
private bool _isEnabled;
public bool IsEnabled 
{
    get => _isEnabled;
    set 
    {
        SetProperty(ref _isEnabled, value);
        SubmitCommand.RaiseCanExecuteChanged();
    }
}
```

### ObservesProperty
In cases where the command should send notifications when a property value changes, you can use the `ObservesProperty` method. When using the `ObservesProperty` method, whenever the value of the supplied property changes, the `DelegateCommand` will automatically call `RaiseCanExecuteChanged` to notify the UI of state changes.

```csharp
public class PageAViewModel : BindableBase
{
    public PageAViewModel()
    {
        SubmitCommand = new DelegateCommand<string>(Submit, CanSubmit).ObservesProperty(() => IsEnabled);
    }

    public DelegateCommand SubmitCommand { get; }

    private bool _isEnabled;
    public bool IsEnabled 
    {
        get => _isEnabled;
        set => SetProperty(ref _isEnabled, value);
    }

    private void Submit(string parameter) {}
    private bool CanSubmit(object parameter) => true;
}
```

>**_NOTE:_** You can chain-register multiple properties for observation when using the `ObservesProperty` method. Example: `ObservesProperty(() => IsEnabled).ObservesProperty(() => CanSave)`.

### ObservesCanExecute
If your `CanExecute` is the result of a simple Boolean property, you can eliminate the need to declare a `CanExecute` delegate, and use the `ObservesCanExecute` method instead. `ObservesCanExecute` will not only send notifications to the UI when the registered property value changes but it will also use that same property as the actual `CanExecute` delegate.

```csharp
public class PageAViewModel : BindableBase
{
    public PageAViewModel()
    {
        SubmitCommand = new DelegateCommand<string>(Submit).ObservesCanExecute(() => IsEnabled);
    }

    public DelegateCommand SubmitCommand { get; }

    private bool _isEnabled;
    public bool IsEnabled 
    {
        get => _isEnabled;
        set => SetProperty(ref _isEnabled, value);
    }

    private void Submit(string parameter) {}
}
```

> **_WARNING:_**
Do not attempt to chain-register `ObservesCanExecute` methods. Only one property can be observed for the `CanExcute` delegate.