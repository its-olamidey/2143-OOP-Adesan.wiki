# **Composition**

By my understanding composition in OOP is a kind of relationship that occurs when you have a HAS-A relationship. For Example A computer has a screen is an example of composition.
Composition is generally used when you want the features of an existing class inside your new class, but not its interface. That is, you embed an object to implement features of your new class, but the user of your new class sees the interface you’ve defined rather than the interface from the original class. To do this, you follow the typical path of embedding private objects of existing classes inside your new class.

```class Engine {

public:
 
 void start() const {}

  void rev() const {}


  void stop() const {}

};


class Wheel {


public:

  void inflate(int psi) const {}

};

class Window {

public:

  void rollup() const {}

  void rolldown() const {}

};

class Door {

public:

  Window window;

  void open() const {}

  void close() const {}
};


class Car {

public:

  Engine engine;

  Wheel wheel[4];

  Door left, right; // 2-door

};

int main() {

  Car car;

  car.left.window.rollup();

  car.wheel[0].inflate(72);

} 
