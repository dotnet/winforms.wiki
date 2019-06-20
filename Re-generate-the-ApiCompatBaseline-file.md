You can build the project that runs APICompat specifying `/p:BaselineApiCompat=true`, e.g. 

```
dotnet msbuild /t:Rebuild ./src/System.Design/src/System.Design.Facade.csproj /p:BaselineApiCompat=true
```