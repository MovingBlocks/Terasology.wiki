## Introduction
Terasology relies on [a custom system](https://github.com/MovingBlocks/Terasology/tree/develop/engine/src/main/java/org/terasology/persistence/typeHandling) to serialize Java objects of arbitrary types. It was initially written to serve as a medium to serialize objects of custom module types in components, but it has now been expanded to be a fully independent serialization library capable of serializing almost every type out-of-the-box.

## Features

This system, however, is format independent; the code handling the serialization of various types does not have to be modified to support a different serialized object format.

The system is designed to support almost every type out of the box

