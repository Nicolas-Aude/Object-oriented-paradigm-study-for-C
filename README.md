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

## Inheritance
"Always prefer composition over inheritance" initially, we will treat the two as effectively the same.
One initial idea is that a structure which inherits from another should contain an instance of the class from which it inherits.
For example, let's take a Player class that inherits from an Entity class.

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

## Polymorphism
For polymorphism, we will take advantage of the fact that the first element of a structure resides at the same address as the structure itself.
To see this for yourself, you can look at the following code :


```C
#include <stdlib.h>
#include <stdio.h>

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

int main(void) {
    Player player = {
        .entity.x = 0,
        .entity.y = 0,
        .points = 100
    };
    printf("Entity address : %p\n",(void*) &player);
    printf("Player address : %p\n",(void*) &(player.entity));


    return EXIT_SUCCESS;
}

```

The output obtained is :

```C
Entity address : 0x7fffac77d2f0
Player address : 0x7fffac77d2f0
```

This will allow us to create Entity-type structures using structures that "inherit" from them. The only difficulty arises when using a method—or any element not defined in the original class—that requires performing a reverse cast. Here is an example :

```C
#include <stdlib.h>
#include <stdio.h>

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

int main(void) {
    Player player = {
        .entity.x = 0,
        .entity.y = 0,
        .points = 100
    };

    Entity * target = (Entity *) &player;
    printf("An entity with a player score (score : %d)\n",((Player *) target) -> points);

    return EXIT_SUCCESS;
}
```
The output obtained is :
```C
An entity with a player score (score : 100)
```
# A few tips
So far, we have set out some foundations for reflection. In practice, however, maintaining such a structure depends on the developer's rigor. The goal of this section is to present a few tips for making our approach more rigorous.



## Constructor
The risk with this type of declaration is that it is vulnerable from every angle. If you want to build a small object-oriented system in C, you will have to deliberately make things more rigid.
We will start by associating each structure with a .c file and a .h file, in order to achieve an object-oriented organization similar to that of C++.

```text
.
├── Makefile
├── bin
├── include
│   ├── Entity.h
│   └── Player.h
└── src
    ├── Entity.c
    ├── Player.c
    └── main.c
```
One approach is to make each structure instantiable only via a constructor. One trick is to include only a forward declaration of the type in the .h file. This way, the compiler does not know the size of the structure in advance, making it impossible to instantiate it. The structure is then defined in the .c file, along with a constructor that serves as the only means to instantiate the object.
For example, let’s first try to instantiate a `Player` without a constructor, using this configuration.

### Entity.h
```C
#ifndef __ENTITY_H
#define __ENTITY_H
typedef struct Entity Entity;
#endif
```
### Player.h
```C
#ifndef __PLAYER_H
#define __PLAYER_H
#include "Entity.h"
typedef struct Player Player;
#endif
```
### main.c
```C
#include <stdlib.h>
#include <stdio.h>
#include "Entity.h"
#include "Player.h"


int main(void) {
    Player player = {
        .entity.x = 0,
        .entity.y = 0,
        .points = 100
    };

    return EXIT_SUCCESS;
}
```
This leads to the error error: 
```text
storage size of ‘player’ isn’t known
```
