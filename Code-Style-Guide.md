## Formatting ##

The default source code format for this project is [Google Java Format](https://github.com/google/google-java-format)

### Setup on Eclipse ###
A google-java-format Eclipse plugin can be downloaded from the releases page. Drop it into the Eclipse drop-ins folder and restart Eclipse to activate the plugin.

The plugin adds a *google-java-format* formatter implementation that can be configured in `Window → Preferences → Java → Code Style → Formatter → Formatter Implementation`.

### Setup on IntelliJ Idea ###

Go to `File → Settings → Plugins → Marketplace`. Type "google-java-format", choose the plugin and install it. 

The plugin will be disabled by default. To enable it in the current project, go to `File → Settings... → google-java-format` Settings (or `IntelliJ IDEA → Preferences... → Other Settings → google-java-format` Settings on macOS) and check the *Enable google-java-format* checkbox. (A notification will be presented when you first open a project offering to do this for you.)

To enable it by default in new projects, use `File → Other Settings → Default Settings...`

When enabled, it will replace the normal Reformat Code action, which can be triggered by the Code menu or with the Ctrl-Alt-L (by default) keyboard shortcut.

## Naming Convention ##

1. Interface names should not contain any markers (like "I" at the start) because it is not necessary for clients to know that type is an interface. Implementations should contain the interface name and a word that describes the purpose of this class, or "Impl" at the end if it is planned to have only one implementation at the moment (only if you cannot imagine something more descriptive).
For example, `CobolTextDocumentService implements TextDocumentService`.

1. If some class implements some pattern (i.e Singleton, Strategy, etc.) then it should be specified in the name.
For example, `CobolErrorStrategy`.

1. Class names should not be too generic or contain some "er"-words - Manager, Server, etc. unless it is some specification or domain requirement.
For example, `MessageManager` is bad, `Messages` is good. If you have a problem with naming, maybe you should split the class, to let every part have only one purpose or abstraction level.

## Code Style ##

1. Methods should contain only one responsibility and one abstraction level. Also, the names should be descriptive.

1. Try to use fewer method parameters as you can. The best practice is to make the method name describing why the parameters are necessary, for example - `getUserBy(long id)`.

1. Avoid (until is not strictly necessary) to pass null as parameter

1. Always extract complicated logical sentences.

1. Use Lombok where it is possible to reduce boilerplate code.

## Commenting  Guide ##

1. Each public method should have a Javadoc comment that describes the parameters and the results (i.e. does it accept or return null if it may be important, that checks for the parameters does it apply). Also, if there is some complicated logic, it should be described in the comment. The best practice would be also to add code examples to the class Javadoc comment.

1. There should be no author section at the comments.

1. Unit tests that are use cases should contain the description and purpose of the case.

1. You should avoid in-code comments unless it is necessary.
