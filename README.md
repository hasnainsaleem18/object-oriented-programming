# Object-Oriented Programming in C++

C++ lab tasks that build up object-oriented programming step by step. Each topic folder has its own README with the task descriptions.

## Run a program

```bash
g++ -std=c++17 "Polymorphism/task1.cpp" -o program && ./program
```

For programs split into headers and sources, compile the `.cpp` files together:

```bash
cd "classes and abjects Pt2/task1" && g++ -std=c++17 q1main.cpp Grocery.cpp -o program && ./program
```

## Topics

Listed roughly from basics to advanced.

| Folder | Programs |
| --- | --- |
| [introduction_to_c++](introduction_to_c%2B%2B) | Seconds to days, hours, minutes and seconds · BMI · burger order · half-diamond pattern |
| [Functions_and_Arrays_in_C++](Functions_and_Arrays_in_C%2B%2B) | Password validation · string operations menu · hotel room booking |
| [structures](structures) | Movie data · student marks and averages |
| [classes and objects](classes%20and%20objects) | Bank account · dice rolling game |
| [classes and abjects Pt2](classes%20and%20abjects%20Pt2) | Grocery inventory · employee salary with overtime |
| [Dynamic Memory Allocation and Copy Constructor](Dynamic%20Memory%20Allocation%20and%20Copy%20Constructor) | Favourite songs list with backup |
| [Composition](Composition) | Contact book with birthdays by month |
| [Friend Function and Friend class](Friend%20Function%20and%20Friend%20class) | Friend functions and classes · operator overloading |
| [INHERITANCE](INHERITANCE) | Animal → Bird and Reptile · multiple inheritance (Skimmer from Boat and Plane) |
| [File Handling and Public Inheritence](File%20Handling%20and%20Public%20Inheritence) | Daily journal saved to file · hourly and salaried employees |
| [Polymorphism](Polymorphism) | Zoo animals with abstract classes and base-class pointer arrays |
| [Pillars Of OOP](Pillars%20Of%20OOP) | Zodiac sign (composition) · UAVs (virtual inheritance) · game characters (polymorphism) |
| [Template Function and Template Class](Template%20Function%20and%20Template%20Class) | `Vector<T>` dot product for 2D and 3D vectors |
| [Vector](Vector) | Shopping cart built on `std::vector` |

## Class diagrams

- [Contact book](Composition/class%20diagram.png)
- [Zodiac sign](Pillars%20Of%20OOP/task1_class_diagram.jpg)
- [UAV hierarchy](Pillars%20Of%20OOP/task2_class_diagram.jpg)

## Concepts covered

Classes and objects · constructors, copy constructors and destructors · encapsulation · composition · single, multiple and virtual inheritance · abstract classes and virtual functions · friend functions · operator overloading · templates · STL vectors · dynamic memory · file handling

## Notes

This is a learning archive, kept as written.

- The template task does not compile as it stands.
- A few tasks are only partly implemented (for example, deleting a song or a contact) or have bugs on edge cases.
