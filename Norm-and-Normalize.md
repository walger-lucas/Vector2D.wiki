# Norm
## const float Norm() const;
Norm is a function that returns the norm of a vector.
# Normalize
## void Normalize();
Normalizes vector that called function. Makes its Norm be equal to one, without changing the direction of the vector.
if vector has all components equal to zero, function does nothing;
## static Vector2D Normalize(const Vector2D& vector);
Normalizes parameter vector. Same stuff as the void Normalize();