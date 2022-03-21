# checkbox widget #

A [GtkFileChooserWidget](http://developer-old.gnome.org/gtk2/2.24/GtkFileChooserWidget.html) that uses [GtkFileChooser](http://developer-old.gnome.org/gtk2/2.24/GtkFileChooser.html)


---


## Definition ##

```
<chooser tag_attr="value"...>
	<default>state</default>
	<variable>varname</variable>
    <height>value</height>
    <width>value</width>
	<sensitive>state</sensitive>
	<input>command</input>
	<input file>filename</input>
	<action signal="type">activity</action>...
	<output file>filename</output>
</chooser>
```

"..." denotes acceptance of multiples of the same thing.

## Tag Attributes ##

See the [GtkCheckButton](http://developer-old.gnome.org/gtk2/2.24/GtkCheckButton.html#GtkCheckButton.object-hierarchy) widget and ancestor class properties.

The following custom tag attributes are available:

| **Name** | **Description** | **Value** | **Since** |
|:---------|:----------------|:----------|:----------|
| block-function-signals | Block signal emissions from functions | `true` or `false` | 0.7.21 |
| default-file<sup>[1]</sup> |	Initial file selection | A file absolute path | 0.8.5|
| fs-filters<sup>[2]</sup> | fileselect function pattern file filters | `pattern|pattern|…` | 0.8.5 |
| fs-filters-mime<sup>[2]</sup> | fileselect function mime-type file filters | ... ([common types](http://en.wikipedia.org/wiki/Internet_media_type#List_of_common_media_types)) | 0.8.5 |

## Directives ##

Some of these may have tag attribute equivalents.

| **Name** | **Description** | **Contents** | **Since** |
|:---------|:----------------|:-------------|:----------|
| default | Initial directory | A directory path, empty for the run directory |  |
| variable | Variable name |  |  |
| variable export="false" | Variable name, not exported to shell |  | 0.8.3 |
| height<sup>[3]</sup>| Initial minimum height| An integer > 0 or -1 to ignore |  |
| width<sup>[3]</sup>| Initial minimum width | An integer > 0 or -1 to ignore  |  |	
| input<sup>[4]</sup>  | Data input source | Shell command |  |
| input file<sup>[4]</sup>  | Data input source | Filename | 0.8.1 |
| sensitive | Sensitive state | `true` or `false` |  |
| action signal="_type_" | Execute command on signal | Shell command |  |
| action signal="_type_" | Perform function on signal | _function_:_parameter_ |  |
| action signal="_type_" condition="_type_" | Execute command on signal conditionally | Shell command | 0.8.3 |
| action signal="_type_" condition="_type_" | Perform function on signal conditionally | _function_:_parameter_  | 0.8.3 |
| output file | Data output target | Filename | 0.8.1 |

## Signals ##

The default signal is "[file-activated](https://developer-old.gnome.org/gtk2/2.24/GtkFileChooser.html#GtkFileChooser-file-activated)", emitted when the user "activates" a file in the file chooser. This can happen by double-clicking on a file in the file list, or by pressing Enter.

The "selection-changed" signal is emitted when there is a change in the set of selected files in the file list.

The "update-preview" signal is emitted when the preview in a file chooser should be regenerated. For example, this can happen when the currently selected file changes. This signal is still emitted even though the current implementation does not display a preview of the selected file.

The "current-folder-changed" signal is emitted when the current folder in a chooser widget changes.

The "confirm-overwrite" signal is emitted whenever it would be appropriate to present a confirmation dialog when the user has selected a file name that already exists. The current implementation never emits this signal.

The following signals are connected-up for all widgets:

[button-press-event](http://developer-old.gnome.org/gtk2/2.24/GtkWidget.html#GtkWidget-button-press-event), [button-release-event](http://developer-old.gnome.org/gtk2/2.24/GtkWidget.html#GtkWidget-button-release-event), [configure-event](http://developer-old.gnome.org/gtk2/2.24/GtkWidget.html#GtkWidget-configure-event), [enter-notify-event](http://developer-old.gnome.org/gtk2/2.24/GtkWidget.html#GtkWidget-enter-notify-event), [leave-notify-event](http://developer-old.gnome.org/gtk2/2.24/GtkWidget.html#GtkWidget-leave-notify-event), [focus-in-event](http://developer-old.gnome.org/gtk2/2.24/GtkWidget.html#GtkWidget-focus-in-event), [focus-out-event](http://developer-old.gnome.org/gtk2/2.24/GtkWidget.html#GtkWidget-focus-out-event), [hide](http://developer-old.gnome.org/gtk2/2.24/GtkWidget.html#GtkWidget-hide), [show](http://developer-old.gnome.org/gtk2/2.24/GtkWidget.html#GtkWidget-show), [realize](http://developer-old.gnome.org/gtk2/2.24/GtkWidget.html#GtkWidget-realize), [key-press-event](http://developer-old.gnome.org/gtk2/2.24/GtkWidget.html#GtkWidget-key-press-event), [key-release-event](http://developer-old.gnome.org/gtk2/2.24/GtkWidget.html#GtkWidget-key-release-event), [map-event](http://developer-old.gnome.org/gtk2/2.24/GtkWidget.html#GtkWidget-map-event), [unmap-event](http://developer-old.gnome.org/gtk2/2.24/GtkWidget.html#GtkWidget-unmap-event)

## Functions ##

The following functions can be performed upon this widget by any widget capable of emitting signals:

| **Type** | **Description** | **Parameter** | **Since** |
|:---------|:----------------|:--------------|:----------|
| enable | Sensitise widget | Variable name |  |
| disable | Desensitise widget | Variable name |  |
| show | Show widget | Variable name | 0.8.1 |
| hide | Hide widget | Variable name | 0.8.1 |
| grabfocus | Grab input focus | Variable name | 0.8.1 |
| refresh | Reload input data | Variable name |  |
| save | Save widget data | Variable name | 0.8.1 |
| clear | Remove all widget data | Variable name |  |

The following general functions can be performed by any widget capable of emitting signals:

| **Type** | **Description** | **Parameter** | **Since** |
|:---------|:----------------|:--------------|:----------|
| break | Break out of actions list | None | 0.8.3 |
| command | Execute command | Shell command |  |
| exit | Exit dialog | A value for the `EXIT` variable |  |
| closewindow | Close dialog | Variable name |  |
| launch | Launch dialog | Variable name | 0.8.1 |
| presentwindow | [Present](http://developer-old.gnome.org/gtk2/2.24/GtkWindow.html#gtk-window-present) dialog | Variable name | 0.8.1 |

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
|variable_is_true(argument) | Value of widget | Variable name | 0.8.5 |
|variable_is_false(argument) | Value of widget | Variable name | 0.8.5 |

true means "true", "yes" or a non-zero value, false means "false", "no" or zero, therefore the shell command is expected to echo one of these values to stdout.

## Notes ##

1. The default file path takes precedence over the default directory. Versions < 0.4.8+ ignore this custom tag. Specify both the default file path and the default directory as a fall-back.
2. Files that match fs-filters are listed after files that match fs-filters-mine.
3. This widget has no default dimensions. Use the height and/or width directives.
4. For input and output directives data is always an absolute file path, as it can be set with the default-file custom tag. 

---
