## About Molecule Framework
Molecule is a light weight java framework written from the ground up to provide a uniform programming model for its users.

The programming model is the same irrespective of whether the application is a command line application, interactive shell application or a http(s) based microservice kind of application.

## Why yet another framework?
The Java platform has quite a lot of well known and mature frameworks out in the wild. Then why do we need yet another one? you may ask.

Here we layout the core philosophy behind the Molecule framework and reasons why the framework will he helpfull for creating software systems on the Java Platform.

## Conceptual View of Molecule based systems
The below diagram illustrates the conceptual view of systems built using the molecule framework

![alt text](./conceptual_architecture.png "Logo Title Text 1")

### Fns
Fns (short for Functions) is molecule's core building block. All of a system's functionality is built using this humble building block.

### Function Bus
The Function Bus is a special Fn which provides the capability to execute other Fns registered in the system

### Shells
The Shell is a logical entity which provides the capability for users / other systems to interact with the system. You can think of the shell as the interactive layer / abstraction provided by the system for it to be used effectively.

### Molecule Kernel
The Molecule kernel is the minimal runtime required by anyone who wants to program on the Molecule Framework.
The Molecule kernel provides all the capabilities for developers to create composable Systems.




