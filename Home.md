Welcome to the HappyHadooping wiki!

Type safe in Scala :+1: 
That means that when you create some new construct, for example, a user class or a factory object, you must describe that object completely - its properties, the type of every property, the classes, objects, and traits that it inherits. When you write functions you must specify precisely what type every argument passed into the method is, and what the type is of the object being returned.

All this work allows the Scala compilers to ensure type safety - eg to make sure that you can only pass users to methods that say that they accept users, and only access properties on those users that have been explicitly declared.
