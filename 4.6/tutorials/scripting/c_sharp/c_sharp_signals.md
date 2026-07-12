::::::::::::::: {#c-signals .document}
[]{#doc-c-sharp-signals}

# C# signals {#c-signals .title}

For a detailed explanation of signals in general, see the
:ref:\`doc_signals\` section in the step by step tutorial.

Signals are implemented using C# events, the idiomatic way to represent
:ref:\`the observer pattern\<doc_key_concepts_signals\>\` in C#. This is
the recommended way to use signals in C# and the focus of this page.

In some cases it\'s necessary to use the older
:ref:\`Connect()\<class_object_method_connect\>\` and
:ref:\`Disconnect()\<class_object_method_disconnect\>\` APIs. See
:ref:\`using_connect_and_disconnect\` for more details.

If you encounter a `System.ObjectDisposedException`{.docutils .literal}
while handling a signal, you might be missing a signal disconnection.
See :ref:\`disconnecting_automatically_when_the_receiver_is_freed\` for
more details.

::: {#signals-as-c-events .section}
# Signals as C# events

To provide more type-safety, Godot signals are also all available
through
[events](https://learn.microsoft.com/en-us/dotnet/csharp/events-overview){.reference
.external}. You can handle these events, as any other event, with the
`+=`{.docutils .literal} and [`-=`{.docutils .literal}](.pre) operators.

``` {.code .csharp .literal-block}

Timer myTimer = GetNode<Timer>("Timer");
myTimer.Timeout += () => GD.Print("Timeout!");
```

In addition, you can always access signal names associated with a node
type through its nested `SignalName`{.docutils .literal} class. This is
useful when, for example, you want to await on a signal (see
:ref:\`doc_c_sharp_differences_await\`).

``` {.code .csharp .literal-block}

await ToSignal(GetTree(), SceneTree.SignalName.ProcessFrame);
```
:::

:::: {#custom-signals-as-c-events .section}
# Custom signals as C# events

To declare a custom event in your C# script, use the
`[Signal]`{.docutils .literal} attribute on a public delegate type. Note
that the name of this delegate needs to end with
`EventHandler`{.docutils .literal}.

``` {.code .csharp .literal-block}

[Signal]
public delegate void MySignalEventHandler();

[Signal]
public delegate void MySignalWithArgumentEventHandler(string myString);
```

Once this is done, Godot will create the appropriate events
automatically behind the scenes. You can then use said events as you\'d
do for any other Godot signal. Note that events are named using your
delegate\'s name minus the final `EventHandler`{.docutils .literal}
part.

``` {.code .csharp .literal-block}

public override void _Ready()
{
    MySignal += () => GD.Print("Hello!");
    MySignalWithArgument += SayHelloTo;
}

private void SayHelloTo(string name)
{
    GD.Print($"Hello {name}!");
}
```

::: {.admonition .warning}
Warning

If you want to connect to these signals in the editor, you will need to
(re)build the project to see them appear.

You can click the **Build** button in the upper-right corner of the
editor to do so.
:::
::::

::: {#signal-emission .section}
# Signal emission

To emit signals, use the `EmitSignal`{.docutils .literal} method. Note
that, as for signals defined by the engine, your custom signal names are
listed under the nested `SignalName`{.docutils .literal} class.

``` {.code .csharp .literal-block}

public void MyMethodEmittingSignals()
{
    EmitSignal(SignalName.MySignal);
    EmitSignal(SignalName.MySignalWithArgument, "World");
}
```

In contrast with other C# events, you cannot use `Invoke`{.docutils
.literal} to raise events tied to Godot signals.

Signals support arguments of any :ref:\`Variant-compatible type
\<c_sharp_variant_compatible_types\>\`.

Consequently, any `Node`{.docutils .literal} or `RefCounted`{.docutils
.literal} will be compatible automatically, but custom data objects will
need to inherit from `GodotObject`{.docutils .literal} or one of its
subclasses.

``` {.code .csharp .literal-block}

using Godot;

public partial class DataObject : GodotObject
{
    public string MyFirstString { get; set; }
    public string MySecondString { get; set; }
}
```
:::

::: {#bound-values .section}
# Bound values

Sometimes you\'ll want to bind values to a signal when the connection is
established, rather than (or in addition to) when the signal is emitted.
To do so, you can use an anonymous function like in the following
example.

Here, the :ref:\`Button.Pressed \<class_BaseButton_signal_pressed\>\`
signal does not take any argument. But we want to use the same
`ModifyValue`{.docutils .literal} for both the \"plus\" and \"minus\"
buttons. So we bind the modifier value at the time we\'re connecting the
signals.

``` {.code .csharp .literal-block}

public int Value { get; private set; } = 1;

public override void _Ready()
{
    Button plusButton = GetNode<Button>("PlusButton");
    plusButton.Pressed += () => ModifyValue(1);

    Button minusButton = GetNode<Button>("MinusButton");
    minusButton.Pressed += () => ModifyValue(-1);
}

private void ModifyValue(int modifier)
{
    Value += modifier;
}
```
:::

::: {#signal-creation-at-runtime .section}
# Signal creation at runtime

Finally, you can create custom signals directly while your game is
running. Use the `AddUserSignal`{.docutils .literal} method for that. Be
aware that it should be executed before any use of said signals (either
connecting to them or emitting them). Also, note that signals created
this way won\'t be visible through the `SignalName`{.docutils .literal}
nested class.

``` {.code .csharp .literal-block}

public override void _Ready()
{
    AddUserSignal("MyCustomSignal");
    EmitSignal("MyCustomSignal");
}
```
:::

::: {#using-connect-and-disconnect-1 .section}
[]{#using-connect-and-disconnect}

# Using Connect and Disconnect

In general, it isn\'t recommended to use
:ref:\`Connect()\<class_object_method_connect\>\` and
:ref:\`Disconnect()\<class_object_method_disconnect\>\`. These APIs
don\'t provide as much type safety as the events. However, they\'re
necessary for :ref:\`connecting to signals defined by GDScript
\<connecting_to_signals_cross_language\>\` and passing
:ref:\`ConnectFlags\<enum_Object_ConnectFlags\>\`.

In the following example, pressing the button for the first time prints
`Greetings!`{.docutils .literal}. `OneShot`{.docutils .literal}
disconnects the signal, so pressing the button again does nothing.

``` {.code .csharp .literal-block}

public override void _Ready()
{
    Button button = GetNode<Button>("GreetButton");
    button.Connect(Button.SignalName.Pressed, Callable.From(OnButtonPressed), (uint)GodotObject.ConnectFlags.OneShot);
}

public void OnButtonPressed()
{
    GD.Print("Greetings!");
}
```
:::

::::::: {#disconnecting-automatically-when-the-receiver-is-freed-1 .section}
[]{#disconnecting-automatically-when-the-receiver-is-freed}

# Disconnecting automatically when the receiver is freed

Normally, when any `GodotObject`{.docutils .literal} is freed (such as
any `Node`{.docutils .literal}), Godot automatically disconnects all
connections associated with that object. This happens for both signal
emitters and signal receivers.

For example, a node with this code will print \"Hello!\" when the button
is pressed, then free itself. Freeing the node disconnects the signal,
so pressing the button again doesn\'t do anything:

``` {.code .csharp .literal-block}

public override void _Ready()
{
    Button myButton = GetNode<Button>("../MyButton");
    myButton.Pressed += SayHello;
}

private void SayHello()
{
    GD.Print("Hello!");
    Free();
}
```

When a signal receiver is freed while the signal emitter is still alive,
in some cases automatic disconnection won\'t happen:

- The signal is connected to a lambda expression that captures a
  variable.
- The signal is a custom signal.

The following sections explain these cases in more detail and include
suggestions for how to disconnect manually.

::: {.admonition .note}
Note

Automatic disconnection is totally reliable if a signal emitter is freed
before any of its receivers are freed. With a project style that prefers
this pattern, the above limits may not be a concern.
:::

:::: {#no-automatic-disconnection-a-lambda-expression-that-captures-a-variable .section}
## No automatic disconnection: a lambda expression that captures a variable

If you connect to a lambda expression that captures variables, Godot
can\'t tell that the lambda is associated with the instance that created
it. This causes this example to have potentially unexpected behavior:

``` {.code .csharp .literal-block}

Timer myTimer = GetNode<Timer>("../Timer");
int x = 0;
myTimer.Timeout += () =>
{
    x++; // This lambda expression captures x.
    GD.Print($"Tick {x} my name is {Name}");
    if (x == 3)
    {
        GD.Print("Time's up!");
        Free();
    }
};
```

``` {.code .text .literal-block}

Tick 1, my name is ExampleNode
Tick 2, my name is ExampleNode
Tick 3, my name is ExampleNode
Time's up!
[...] System.ObjectDisposedException: Cannot access a disposed object.
```

On tick 4, the lambda expression tries to access the `Name`{.docutils
.literal} property of the node, but the node has already been freed.
This causes the exception.

To disconnect, keep a reference to the delegate created by the lambda
expression and pass that to [`-=`{.docutils .literal}](.pre). For
example, this node connects and disconnects using the
`_EnterTree`{.docutils .literal} and `_ExitTree`{.docutils .literal}
lifecycle methods:

``` {.code .csharp .literal-block}

[Export]
public Timer MyTimer { get; set; }

private Action _tick;

public override void _EnterTree()
{
    int x = 0;
    _tick = () =>
    {
        x++;
        GD.Print($"Tick {x} my name is {Name}");
        if (x == 3)
        {
            GD.Print("Time's up!");
            Free();
        }
    };
    MyTimer.Timeout += _tick;
}

public override void _ExitTree()
{
    MyTimer.Timeout -= _tick;
}
```

In this example, `Free`{.docutils .literal} causes the node to leave the
tree, which calls `_ExitTree`{.docutils .literal}. `_ExitTree`{.docutils
.literal} disconnects the signal, so `_tick`{.docutils .literal} is
never called again.

The lifecycle methods to use depend on what the node does. Another
option is to connect to signals in `_Ready`{.docutils .literal} and
disconnect in `Dispose`{.docutils .literal}.

::: {.admonition .note}
Note

Godot uses
[Delegate.Target](https://learn.microsoft.com/en-us/dotnet/api/system.delegate.target){.reference
.external} to determine what instance a delegate is associated with.
When a lambda expression doesn\'t capture a variable, the generated
delegate\'s `Target`{.docutils .literal} is the instance that created
the delegate. When a variable is captured, the `Target`{.docutils
.literal} instead points at a generated type that stores the captured
variable. This is what breaks the association. If you want to see if a
delegate will be automatically cleaned up, try checking its
`Target`{.docutils .literal}.

`Callable.From`{.docutils .literal} doesn\'t affect the
`Delegate.Target`{.docutils .literal}, so connecting a lambda that
captures variables using `Connect`{.docutils .literal} doesn\'t work any
better than `+=`{.docutils .literal}.
:::
::::

::: {#no-automatic-disconnection-a-custom-signal .section}
## No automatic disconnection: a custom signal

Connecting to a custom signal using `+=`{.docutils .literal} doesn\'t
disconnect automatically when the receiving node is freed.

To disconnect, use [`-=`{.docutils .literal}](.pre) at an appropriate
time. For example:

``` {.code .csharp .literal-block}

[Export]
public MyClass Target { get; set; }

public override void _EnterTree()
{
    Target.MySignal += OnMySignal;
}

public override void _ExitTree()
{
    Target.MySignal -= OnMySignal;
}
```

Another solution is to use `Connect`{.docutils .literal}, which does
disconnect automatically with custom signals:

``` {.code .csharp .literal-block}

[Export]
public MyClass Target { get; set; }

public override void _EnterTree()
{
    Target.Connect(MyClass.SignalName.MySignal, Callable.From(OnMySignal));
}
```
:::
:::::::
:::::::::::::::
