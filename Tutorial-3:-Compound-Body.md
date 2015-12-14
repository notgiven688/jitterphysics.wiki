In this tutorial we use the `CompoundShape` to add two sub-`BoxShapes` to it. 
You can use compound shapes to build new shapes out of the basic shapes. For 
example, a car chassis could be made of a compound shapes. This is a common 
technique to save a lot of computation time.

![Figure 3](https://github.com/mattleibow/jitterphysics/blob/wiki/images/figure-3.jpg)

_Figure 3: Tutorial 3 - Two boxes form a compound compound body._
 
    // Build the CompoundShape.TransformedShape structure,
    // containing "normal" shapes and position/orientation
    // information.
    CompoundShape.TransformedShape[] transformedShapes =
        new CompoundShape.TransformedShape[2];
    
    // Create a rotation matrix (90°)
    Matrix matrix = Matrix.CreateRotationX(MathHelper.PiOver2);
    JMatrix rotated = Conversion.ToJitterMatrix(matrix);
    
    // the first "sub" shape. A rotatated boxShape.
    transformedShapes[0] = new CompoundShape.TransformedShape(
        boxShape, rotated, JVector.Zero);
    
    // the second "sub" shape.
    transformedShapes[1] = new CompoundShape.TransformedShape(
        boxShape, JMatrix.Identity, JVector.Zero);
    
    // Pass the CompoundShape.TransformedShape structure to the compound shape.
    CompoundShape compoundShape = new CompoundShape(transformedShapes);
    
    RigidBody compoundBody = new RigidBody(compoundShape);
