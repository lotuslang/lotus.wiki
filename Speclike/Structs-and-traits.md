# Struct and traits

Stuff that's figured out :

- structs automatically implement :
  
  - Tuples/deconstruction

- struct grammar is either "normal" (i.e. like csharp-style structs), or it can be csharp-record like :
  
  ```csharp
  public struct User(string Username, string FirstName, string LastName, int ID);
  ```
  
  This is equivalent to : 
  
  ```csharp
  public struct User {
      string FirstName { get; }
      string LastName { get; }
      string Username { get; }
      int ID { get; }
  
      public User(string firstName, string lastName, string username, int ID) {
          // initialize variables
      }
  }
  ```

- Structs can inherit from other structs, like so :
  
  ```csharp
  public struct User::PrivilegedUser(AccessLevel access);
  ```
  
  The constructor is automatically made by putting the base constructor('s signature) at the start, and then adding the derived constructor('s signature) at the end. To change the position of base/derived arguments, you can use `...` like so :
  
  ```csharp
  public struct User::PrivilegedUser(AccessLevel AccessLevel, ...);
  public struct PrivilegedUser::SpecialUser(SpecialType Type, ..., string NamePrefix)
  ```
  
  If you want to automatically deduce some base argument from the derived one, you can use this syntax :
  
  ```csharp
  public struct SpecialUser::AdminUser() : base(Type = SpecialType.Admin, AccessLevel = AccessLevel.Admin);
  ```

- structs != records

- if you want records like in csharp, use the record keyword