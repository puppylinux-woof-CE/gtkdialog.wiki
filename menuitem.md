# menuitem widget #

Gtk2: A [GtkMenuItem](https://developer-old.gnome.org/gtk2/2.24/GtkMenuItem.html), [GtkCheckMenuItem](https://developer-old.gnome.org/gtk2/2.24/gtk2-gtkcheckmenuitem.html#GtkCheckMenuItem), [GtkRadioMenuItem](https://developer-old.gnome.org/gtk2/2.24/GtkRadioMenuItem.html) or [GtkImageMenuItem](https://developer-old.gnome.org/gtk2/2.24/GtkImageMenuItem.html)

Gtk3: A [GtkMenuItem](https://docs.gtk.org/gtk3/class.MenuItem.html), [GtkCheckMenuItem](https://docs.gtk.org/gtk3/class.CheckMenuItem.html), [GtkRadioMenuItem](https://docs.gtk.org/gtk3/class.RadioMenuItem.html) or [GtkImageMenuItem](https://docs.gtk.org/gtk3/class.ImageMenuItem.html)

---


## Definition ##

```
<menuitem tag_attr="value"...>
	<label>text</label>
	<variable>varname</variable>
	<height>value</height>
	<width>value</width>
	<input>command</input>
	<input file>filename</input>
	<sensitive>state</sensitive>
	<action>activity</action>...
	<action signal="type">activity</action>...
	<action function="type">parameter</action>...
	<output file>filename</output>
</menuitem>
```

"..." denotes acceptance of multiples of the same thing.

## Tag Attributes ##

See the GtkMenuItem, GtkCheckMenuItem, GtkRadioMenuItem or GtkImageMenuItem widget and ancestor class properties.

The following custom tag attributes are available:

| **Name** | **Description** | **Value** | **Since** |
|:---------|:----------------|:----------|:----------|
| block-function-signals | Block signal emissions from functions | `true` or `false` | 0.7.21 |
| file-monitor | Emit signal when input file(s) change | `true` or `false` | 0.8.1 |
| auto-refresh | Auto refresh when input file(s) change | `true` or `false` | 0.8.1 |
| accel-key | Accelerator key | A decimal or hexadecimal value ([full list](https://gitlab.gnome.org/GNOME/gtk/-/blob/main/gdk/gdkkeysyms.h)) | 0.7.21 |
| accel-mods<sup>[1]</sup> | Accelerator modifiers | A decimal or hexadecimal value ([full list](https://gitlab.gnome.org/GNOME/gtk/-/blob/main/gdk/gdktypes.h)) | 0.7.21 |
| icon-name<sup>[2]</sup> | GTK theme icon name |  | 0.7.21 |
| stock-id | GTK stock icon ID | `gtk-about`, `gtk-add`, ... ([full list](https://developer-old.gnome.org/gtk2/2.24/gtk2-Stock-Items.html#GTK-STOCK-ABOUT:CAPS) - Gtk2) | 0.7.21 |
| image-name | Image filename |  | 0.7.21 |
| checkbox | Active state | `true` or `false` | 0.7.21 |
| radiobutton | Active state | `true` or `false` | 0.7.21 |

## Directives ##

Some of these may have tag attribute equivalents.

| **Name** | **Description** | **Contents** | **Since** |
|:---------|:----------------|:-------------|:----------|
| label | Initial text |  |  |
| variable | Variable name |  |  |
| variable export="false" | Variable name, not exported to shell |  | 0.8.3 |
| height | Image scaling dimension | An integer > `0` or `-1` to ignore | 0.7.21 |
| width | Image scaling dimension | An integer > `0` or `-1` to ignore | 0.7.21 |
| input | Data input source | Shell command | 0.7.21 |
| input file<sup>[3]</sup> | Data input source | Filename | 0.7.21 |
| sensitive | Sensitive state | `true` or `false` | 0.7.21 |
| action | Execute command on default signal | Shell command<sup>[4]</sup> |  |
| action | Perform function on default signal | _function_:_parameter_<sup>[4]</sup> |  |
| action signal="_type_" | Execute command on signal | Shell command<sup>[4]</sup> |  |
| action signal="_type_" | Perform function on signal | _function_:_parameter_<sup>[4]</sup> |  |
| action function="_type_" | Perform function on default signal | _parameter_<sup>[4]</sup> | 0.8.3 |
| action condition="_type_" | Execute command on default signal conditionally | Shell command<sup>[4]</sup> | 0.8.3 |
| action condition="_type_" | Perform function on default signal conditionally | _function_:_parameter_<sup>[4]</sup> | 0.8.3 |
| action signal="_type_" condition="_type_" | Execute command on signal conditionally | Shell command<sup>[4]</sup> | 0.8.3 |
| action signal="_type_" condition="_type_" | Perform function on signal conditionally | _function_:_parameter_<sup>[4]</sup> | 0.8.3 |
| action function="_type_" condition="_type_" | Perform function on default signal conditionally | _parameter_<sup>[4]</sup> | 0.8.3 |
| output file | Data output target | Filename | 0.7.21 |

## Signals ##

The default signal for the checkbox and radiobutton menuitem widgets is "toggled" ([Gtk2](https://developer-old.gnome.org/gtk2/2.24/gtk2-gtkcheckmenuitem.html#GtkCheckMenuItem-toggled), [Gtk3](https://docs.gtk.org/gtk3/signal.CheckMenuItem.toggled.html)), emitted when the state is changed, otherwise the default signal is "activate" ([Gtk2](https://developer-old.gnome.org/gtk2/2.24/GtkMenuItem.html#GtkMenuItem-activate), [Gtk3](https://docs.gtk.org/gtk3/signal.MenuItem.activate.html)), emitted when the item is activated.

All widgets emit the "activate" signal.

The "file-changed" signal is emitted if file-monitor is true and the input file being monitored has changed.

The following signals are connected-up for all widgets:

__Gtk2:__  [button-press-event](https://developer-old.gnome.org/gtk2/2.24/GtkWidget.html#GtkWidget-button-press-event), [button-release-event](https://developer-old.gnome.org/gtk2/2.24/GtkWidget.html#GtkWidget-button-release-event), [configure-event](https://developer-old.gnome.org/gtk2/2.24/GtkWidget.html#GtkWidget-configure-event), [enter-notify-event](https://developer-old.gnome.org/gtk2/2.24/GtkWidget.html#GtkWidget-enter-notify-event), [leave-notify-event](https://developer-old.gnome.org/gtk2/2.24/GtkWidget.html#GtkWidget-leave-notify-event), [focus-in-event](https://developer-old.gnome.org/gtk2/2.24/GtkWidget.html#GtkWidget-focus-in-event), [focus-out-event](https://developer-old.gnome.org/gtk2/2.24/GtkWidget.html#GtkWidget-focus-out-event), [hide](https://developer-old.gnome.org/gtk2/2.24/GtkWidget.html#GtkWidget-hide), [show](https://developer-old.gnome.org/gtk2/2.24/GtkWidget.html#GtkWidget-show), [realize](https://developer-old.gnome.org/gtk2/2.24/GtkWidget.html#GtkWidget-realize), [key-press-event](https://developer-old.gnome.org/gtk2/2.24/GtkWidget.html#GtkWidget-key-press-event), [key-release-event](https://developer-old.gnome.org/gtk2/2.24/GtkWidget.html#GtkWidget-key-release-event), [map-event](https://developer-old.gnome.org/gtk2/2.24/GtkWidget.html#GtkWidget-map-event), [unmap-event](https://developer-old.gnome.org/gtk2/2.24/GtkWidget.html#GtkWidget-unmap-event)
__Gtk3:__  [button-press-event](https://docs.gtk.org/gtk3/signal.Widget.button-press-event.html), [button-release-event](https://docs.gtk.org/gtk3/signal.Widget.button-release-event.html), [configure-event](https://docs.gtk.org/gtk3/signal.Widget.configure-event.html), [enter-notify-event](https://docs.gtk.org/gtk3/signal.Widget.enter-notify-event.html), [leave-notify-event](https://docs.gtk.org/gtk3/signal.Widget.leave-notify-event.html), [focus-in-event](https://docs.gtk.org/gtk3/signal.Widget.focus-in-event.html), [focus-out-event](https://docs.gtk.org/gtk3/signal.Widget.focus-out-event.html), [hide](https://docs.gtk.org/gtk3/signal.Widget.hide.html), [show](https://docs.gtk.org/gtk3/signal.Widget.show.html), [realize](https://docs.gtk.org/gtk3/signal.Widget.realize.html), [key-press-event](https://docs.gtk.org/gtk3/signal.Widget.key-press-event.html), [key-release-event](https://docs.gtk.org/gtk3/signal.Widget.key-release-event.html), [map-event](https://docs.gtk.org/gtk3/signal.Widget.map-event.html), [unmap-event](https://docs.gtk.org/gtk3/signal.Widget.unmap-event.html)

## Functions ##

The following functions can be performed upon this widget by any widget capable of emitting signals:

| **Type** | **Description** | **Parameter** | **Since** |
|:---------|:----------------|:--------------|:----------|
| enable | Sensitise widget | Variable name |  |
| disable | Desensitise widget | Variable name |  |
| show | Show widget | Variable name | 0.8.1 |
| hide | Hide widget | Variable name | 0.8.1 |
| activate | Activate widget | Variable name | 0.8.1 |
| refresh | Reload input data | Variable name | 0.7.21 |
| save | Save widget data | Variable name | 0.7.21 |

The following general functions can be performed by any widget capable of emitting signals:

| **Type** | **Description** | **Parameter** | **Since** |
|:---------|:----------------|:--------------|:----------|
| break | Break out of actions list | None | 0.8.3 |
| command | Execute command | Shell command |  |
| exit | Exit dialog | A value for the `EXIT` variable |  |
| closewindow | Close dialog | Variable name |  |
| launch | Launch dialog | Variable name |  |
| presentwindow | Present dialog | Variable name | 0.8.1 |

## Conditions ##

The following conditions can be used within the condition attribute of action directives:

| **Type** | **Description** | **Argument** | **Since** |
|:---------|:----------------|:-------------|:----------|
| active\_is\_true(_argument_) | Active state of toggle widget | Variable name | 0.8.3 |
| active\_is\_false(_argument_) | Active state of toggle widget | Variable name | 0.8.3 |
| command\_is\_true(_argument_) | Output of shell command | Shell command | 0.8.3 |
| command\_is\_false(_argument_) | Output of shell command | Shell command | 0.8.3 |
| file\_is\_true(_argument_) | Contents of a file | Filename | 0.8.3 |
| file\_is\_false(_argument_) | Contents of a file | Filename | 0.8.3 |
| sensitive\_is\_true(_argument_) | Sensitive state of widget | Variable name | 0.8.3 |
| sensitive\_is\_false(_argument_) | Sensitive state of widget | Variable name | 0.8.3 |
| visible\_is\_true(_argument_) | Visible state of widget | Variable name | 0.8.3 |
| visible\_is\_false(_argument_) | Visible state of widget | Variable name | 0.8.3 |
| variable_is_true(argument) | Value of widget | Variable name | 0.8.5 |
| variable_is_false(argument) | Value of widget | Variable name | 0.8.5|

true means "true", "yes" or a non-zero value, false means "false", "no" or zero, therefore the shell command is expected to echo one of these values to stdout.

## Notes ##

1. SHIFT is 1, CTRL is 4 and ALT is 8 and you can OR them together.

2. Theme icons default to 16 and do not scale or refresh (the height or width directives can be used to request a size).

3. The input file directive is used exclusively by the checkbox and radiobutton menuitem widgets since the "image-name" custom tag attribute would contain any image filename.

4. The checkbox and radiobutton menuitem widgets' actions can be conditionally executed (based upon their active state) by prepending their contents with `if true` or `if false` although 0.8.3 introduced a dedicated condition attribute which may be more suitable.


---
