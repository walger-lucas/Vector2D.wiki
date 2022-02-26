# Sum
Sum is a function with two overloads, used to sum two vectors with vector addition.

## void Sum(const Vector2D& vector);
The vector2d that called this function has its value changed with the sum of itself with the vector parameter.

## static Vector2D Sum(const Vector2D& vector1,const Vector2D& vector2);
A new Vector2D is created with the addition of the two vector parameters.

# Subtract
Subtract is a function with two overloads, used to sum two vectors with vector subtraction

## void Subtract(const Vector2D& vector);
The vector2d that called this function has its value subtracted by the vector parameter;

## static Vector2D Subtract(const Vector2D& vector1,const Vector2D& vector2);
A new Vector2D is created with the subtraction of the two vector parameters in the order given, vec1 - vec2.