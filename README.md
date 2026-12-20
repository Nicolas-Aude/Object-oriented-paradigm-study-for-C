# Object-oriented-paradigm-study-for-C
This project aims to implement small-scale applications of the object-oriented paradigm in C. It will consist of various archives, each presenting different tests—ranging from basic to more advanced—of applying object-oriented programming in C.

# Motivations
Unlike its successor, C++, the C language was not originally designed for an object-oriented paradigm. However, the theories underlying the object-oriented paradigm are independent of their implementation—as demonstrated by UML—making it an interesting exercise to explore how the strengths of this programming style can be leveraged within a very low-level language.

# Main ideas
Here, we will look at how to emulate the concepts of abstraction, encapsulation, inheritance, and polymorphism.

'''C
typedef struct Entity Entity;

struct Entity {
    int x, y;
    void (*move)(int x, int y, Entity *self);
};


void move(int x, int y, Entity * self) {
    (self->x) += x;
    (self->y) += y;
}
'''
