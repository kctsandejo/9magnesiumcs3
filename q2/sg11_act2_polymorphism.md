1. 
## a. What is duck typing, as explained in the video?
In the video, duck typing is introduced through the saying, "If it looks like a duck and quacks like a duck, it must be a duck." In programming , it acts as a similar way to inheritance for achieving polymorphism. However,instead of strictly checking an object's class data type before running a piece of code, Python simply checks if the object has the right attributes and methods. Thus, as long as an object behaves the way the program expects it to, Python will treat it just like any other object, regardless of where it actually came from.

## b. What did the Car class need to have so it could work inside the same loop as Dog and Cat, even if it does not inherit from the Animal class?
Even though Car doesn't inherit from the Animal parent class, all it needed to run smoothly inside the same loop was its own speak() method. Because Python relies on duck typing, the loop doesn't stop to ask whether Car is officially an Animal.,It only checks whether Car knows how to respond when speak() is called. By giving Car that same method, it meets the  requirement to fit right in with the animal objects.

## 2. Python Source
[Python code](https://github.com/kctsandejo/9magnesiumcs3/blob/main/q2%2Fsg11_2_code_polymorphism.py)

## 3. How does the code in 2.2 demonstrate polymorphism?
The code demonstrates polymorphism because different vehicle objects such as Car, Boat, and Drone respond uniquely to the same method call. Even though they represent different types of objects, each class implements the same required method. This allows the program to execute them inside a single loop while producing different outputs.
