# Classes

## Inheritance 

Inheritance is a mechanism which allows child class to inherit the properties of base-class. Objects of child class will have access to attributes and methods of parent class. If child class inherits parent class, then parent class is called **super-class** and child class is called **subclass**. 


![Inheritance-1](https://user-images.githubusercontent.com/110398433/191458387-7e5dfb79-50e1-407c-8bbd-11309206548a.png)

          Fig-1 Inheritance memory diagram


Inheritance is done by keyword **'extends'** which allows access to all class members of parent class.

![Inheritance-2new-Page-2 (1)](https://user-images.githubusercontent.com/110398433/191459182-bfd3fb8c-df63-407d-8b5d-46eaeeb003b2.jpg)

          Fig-2 Functionality of extends keyword

From the above fig-2, we can clearly see that all the instantiation steps are reduced down to one single keyword **'extends'** which allows to have all the class members of parent to the child.

**code snippet**:-
```
  class A;
    int a = 5;
    function void disp();
      $display("1.Value of a = %0d",a);
    endfunction:disp
 
  endclass:A
 
  class B extends A;
   int a = 6;
   function void display();
      $display("2.Value of a = %0d",a);
   endfunction:display
 
  endclass:B
 
  module inh_sam();
     B b1;
     initial begin
      b1 = new;
      b1.a = 10;
      b1.disp();
      b1.display();
 
     end
  endmodule:inh_sam 
```

**Output**:-


## Polymorphism
Polymorphism allows to access the sub-class methods using super-class objects. Any subclass object can be assigned to super-class object. In polymorphism,  