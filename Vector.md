# Vectors
The vector API is something that is boring on the face of it, but required for so much so should not be underestimated. The Vector API is part of ShipsCore and does not require a implementation. 

A vector is a set of numbers stored into a single object. It is immutable (and thread safe). ShipsCore's vectors are designed for maths operations, so you can simply process math operations such as to find the distance between two vectors, multiplying, finding the sum, etc. 

## Meta

* **Importance:** HIGH
* **Ease** SIMPLE
* **Implementation Specific** FALSE

## Usage
The vector API is used within ShipsCore in a lot of of places, here are some examples.

Entity velocity
Chunk Position
Block Position
Exact Position

## Types

Typically if a API provides a Vector implmentation is can only store three numbers stored in the format of XYZ. While ShipsCore does have a three number based Vector, it has so much more, however lets start of with the typical implementation. 

### Vector3


    Vector3<Integer> vector = Vector3.valueOf(1, 2, 5);

The following is a example of creating a three integer Vector. While you can use a typical constructor to create a instance of Vector3, its more complex as you need to specify the convertion from BigDecimal to the number type, so using ```valueOf``` is a much more simple way of creating a Vector. 

### Vector2

    Vector2<Integer> vector = Vector2.valueOf(2, 1);

Vector2 holds two numbers in the form of XZ. This is designed for Minecraft which uses the form of XYZ. Vector2 was designed for a birds eye view on the game, hence why its XZ instead of XY. 

### General

You can convert any vector to another number type by doing the following

    Vector3<Double> vectorD = Vector3.valueOf(0.1, 0.5, 0.2);
    Vector3<Integer> vectorI = vectorD.toVector(d -> d.intValue());

This keeps the values from the BigDecimal, however changes the output value types, this means if you convert a double to a int and then back to a double, the original double type will have the exact output as the end double. 

Please note, all first party Vector implementations will extend the [Vector](https://github.com/Minecraft-Ships/ShipsCore/blob/master/src/main/java/org/core/vector/Vector.java) class. This is where the majority of the functions will be stored, this includes the plus, divide, multiply, etc. Each of these methods require a Vector to be provided as a parameter, however the vector must be of the same type of the implementation. This bit of information shouldn't need to be known, however for those interested or need to know for other software, there you go. 