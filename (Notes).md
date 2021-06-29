It should be possible to access constant of a constrained generic type (obviously, only if the base constrain class has any const/static members)

Example :

   ```csharp
   // @INode.cs
   public interface INode<this TThis> {
      public const TThis NULL;
   }
   ```
   
   ```csharp
   // @Parser.cs
   public class Parser<T> where T is INode {
      public static readonly T Default => T.NULL;
   }
   ```

   ```csharp
   // @SomeFile.cs
   public void GetNullOf<T>(T t) => t.NULL;
   ```