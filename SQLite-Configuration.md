# Configuring SQLite on Windows

1. Add initial migration for core app functionality (non-identity)
    - ```console
      dotnet ef migrations add "ModelsInitialCreate"
      ````
2. Create core just blog tables
    - ```console
      dotnet ef database update
      ```
3. Add initial migration for identity functionality
    - ```console
      dotnet ef migrations add "IdentityInitialCreate"
      ````
4. Create identity tables
    - ```console
      dotnet ef database update
      ```
5.