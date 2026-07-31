Just for fun, here's a super simple set of classes that are very similar to a mathematical exercise I did in an introductory course- with the modification of using fractions internally. 

```class Square {
private:
	fraction side;

public:
	Square() : side(1) {}
	Square(fraction s) : side(s) {}

	fraction area() {
		return side * side;
	}
	fraction perimeter() {
		return side * 4;
	}
};

class Circle {
private:
	fraction radius;
	const fraction PI;

public:

	Circle() : radius(0), PI(3823, 27000, 3) {}
	Circle(fraction r) : radius(r), PI(3823, 27000, 3) {}
	fraction area() {
		return radius * radius * PI;
	}
	fraction perimeter() {
		return 2 * radius * PI;
	}
};

class Rectangle {
private:
	fraction length, width;

public:
	Rectangle() : length(1), width(1) {}
	Rectangle(fraction l, fraction w) : length(l), width(w) {}

	fraction area() {
		return length * width;
	}
	fraction perimeter() {
		return (length * 2) + (width * 2);
	}
};```
By using fractions in the internal representation, precise areas and perimeters can be tracked without risk of bothersome floating point error. 