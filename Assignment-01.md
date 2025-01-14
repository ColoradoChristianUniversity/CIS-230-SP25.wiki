## The `dotnet` Command Line

### Create Your Project  
1. **Create Solution & Project**  
   ```bash
   dotnet new sln -n Client  
   dotnet new console -n Client -o Client  
   dotnet sln Client.sln add Client/Client.csproj  
   ```  

2. **Add Configuration Files**  
   ```bash
   dotnet new gitignore  
   dotnet new editorconfig  
   ```  

### Test Your Project  
1. **Restore, Build & Run**  
   ```bash
   dotnet restore  
   dotnet build  
   dotnet run --project Client  
   ```  

### Debug in VSCode  
1. Open VSCode: `code .`  
2. Configure `ctrl+,`: "Csharp debug console" → `externalTerminal`.  
3. Generate C# assets: `.NET: Generate Assets for Build and Debug`.  
4. Start debugging with `F5`.  

### Add Client.Library Class Library  
1. **Create & Add Class Library**  
   ```bash
   dotnet new classlib -n Client.Library -o Client.Library  
   dotnet sln Client.sln add Client.Library/Client.Library.csproj  
   dotnet add Client/Client.csproj reference Client.Library/Client.Library.csproj  
   ```  

2. **Restore & Build**  
   ```bash
   dotnet restore  
   dotnet build  
   ```  

### Rename and Edit Class1.cs  
1. Rename `Client.Library/Class1.cs` to `Greeting.cs`.  
2. Open `Greeting.cs` and replace the content with:  
   ```csharp
   namespace Client.Library;

   public class Greeting
   {
       public static string SayHello(string name) => $"Hello, {name}!";
   }
   ```  

### Update Program.cs to Use Library  
1. Open `Client/Program.cs`.  
2. Replace the content with:  
   ```csharp
   using Client.Library;

   Console.WriteLine(Greeting.SayHello("World"));
   ```  

3. **Run Updated Code**  
   ```bash
   dotnet run --project Client  
   ```  

### Commit Your Changes  
1. Stage changes: `git add .`  
2. Commit: `git commit -m "Add Client.Library, rename Class1 to Greeting, and integrate with Client"`  
3. Push: `git push`.  