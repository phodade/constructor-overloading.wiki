# Constructor Overloading:

* Whenever we have more than one constructor in our class then it is called Constructor Overloading.

* In constructor overloading number of parameters or parameters should be different.

* Constructor overloading in Java is when you create multiple constructors within a class, each having a different set of parameters. 

* It's like having different doors to enter a building, where each door requires different keys to open.

*  By overloading constructors, you provide flexibility in how objects of your class can be created, allowing them to be initialized in various ways depending on the parameters provided.

* We use constructor overloading in Java to provide different ways to create objects of a class.

# Example:

   public class Box {

    double width, height, depth;
    int boxNo;
 
    // constructor used when all dimensions and
    // boxNo specified
  Box(double w, double h, double d, int num)

    {

        width = w;
        height = h;
        depth = d;
        boxNo = num;
    }
 
    // constructor used when no dimensions specified
    Box()
    {
        // an empty box
        width = height = depth = 0;
    }
 
    // constructor used when only boxNo specified
    Box(int num)
    {
        // constructor from parameterized constructor
        this();
 
        boxNo = num;
    }
 
    public static void main(String[] args)
    {
        // create box using only boxNo
        Box box1 = new Box(1);
 
        // getting initial width of box1
        System.out.println(box1.width);
    }
}

Output

0.0

As we can see in the above program we called Box(int num) constructor during object creation using only box number. By using this() statement inside it, the default constructor(Box()) is implicitly called from it which will initialize the dimension of Box with 0. 

Note : The constructor calling should be first statement in the constructor body.

## When do we need Constructor Overloading?

Sometimes there is a need of initializing an object in different ways. This can be done using constructor overloading.
