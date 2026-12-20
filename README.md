# Object-oriented-paradigm-study-for-C
This project aims to implement small-scale applications of the object-oriented paradigm in C. It will consist of various archives, each presenting different tests—ranging from basic to more advanced—of applying object-oriented programming in C.

# Motivations
Unlike its successor, C++, the C language was not originally designed for an object-oriented paradigm. However, the theories underlying the object-oriented paradigm are independent of their implementation—as demonstrated by UML—making it an interesting exercise to explore how the strengths of this programming style can be leveraged within a very low-level language.

# Main ideas
Here, we will look at how to emulate the concepts of abstraction, encapsulation, inheritance, and polymorphism.

The ideal tool for emulating the concept of a class is the structure, combined with the use of function pointers. This approach makes it possible to store both attributes and methods—the latter via pointers. We will then refine our implementation by incorporating a few subtle features of the C language.

```C
typedef struct Entity Entity;

struct Entity {
    int x, y;
    void (*move)(int x, int y, Entity *self);
};


void move(int x, int y, Entity * self) {
    (self->x) += x;
    (self->y) += y;
}
```

## Inheritance & polymorphism
"Always prefer composition over inheritance" initially, we will treat the two as effectively the same.
One initial idea is that a structure which inherits from another should contain an instance of the class from which it inherits.
For example, let's take a Player class that inherits from an Entity class.

<table align="center">
<tr>
<td align="center" width="50%" valign="top">

```C
typedef struct Entity Entity;

struct Entity {
    int x, y;

    void (*update)(Entity *self);
    void (*destroy)(Entity *self);
};

typedef struct {
    Entity entity;
    int points;
} Player;
```
</td>
<td align="center" width="50%" valign="top">
    
```mermaid
classDiagram
    Entity <|-- Player 

    class Entity {
        +void (*update)(Entity* self)
        +void (*destroy)(Entity* self)
    }

    class Player {
    }
```mermaid
</td>
</tr>
</table>
