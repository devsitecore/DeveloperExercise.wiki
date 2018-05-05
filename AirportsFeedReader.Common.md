This project contains the cross cuttings/common functionalities. Mainly, it contains some extension methods and contains the dependency injection container initialization logic.

## Extensions

### string.ConvertToApplicationRootPath
This is used in couple of places. This basically converts a relative path to rooted path of the application. Paths starting with ~\ will be converted to path inside the application.

### UnityContainer.Resolve
Latest version of Unity does not have a handy method Container.Resolve<Type>(). This is added to make the code cleaner.

## DependencyInjection
A singleton DependencyInjection class is added that can be used to initialize the container. This is used in Web and Tests project. This can also be used in cases where we want to resolve a type explicitly in code.

