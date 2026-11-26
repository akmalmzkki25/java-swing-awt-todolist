## Pengenalan Java Swing/AWT

A small to-do list desktop application built with Java Swing and AWT as an introduction to GUI programming and event listeners.

## Features

- Type a task and add it to the list with the ADD button
- Select a task and remove it with the DELETE button
- Dialog messages for success and for errors (adding an empty task, deleting from an empty list)

Tasks are kept in memory only and are not saved between runs.

## Tech stack

- Java
- Swing and AWT (`JFrame`, `JList`, `JButton`, `JOptionPane`, `ActionListener`)

## Structure

```
ToDoList.java   the window: labels, input field, task list and buttons
Action.java     button listeners, the task list state, and the main method
TP13.iml        IDE module file
```

## Run it

Both sources declare the package `praktikum.java_swing_awt_todolist`, so the simplest way to run them is to open the repository as a project in a Java IDE and run the `main` method in `Action.java`.

From the command line, with a JDK installed, you can also place the two files in a `praktikum/java_swing_awt_todolist` folder and run:

```bash
javac praktikum/java_swing_awt_todolist/*.java
java -cp . praktikum.java_swing_awt_todolist.Action
```
