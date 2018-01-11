For windows we need to cook required deps;

install vcpkg;

```
git clone https://github.com/Microsoft/vcpkg.git
cd vcpkg
bootstrap-vcpkg.bat
vcpkg integrate install
```

install boost & libsodium;

```
vcpkg install boost-system
vcpkg install libsodium
```

cake nuget packages;

```
vcpkg.exe export --nuget --nuget-id=libcryptonote.x86.deps --nuget-version=0.0.1 boost-system
vcpkg.exe export --nuget --nuget-id=libmultihash.x86.deps --nuget-version=0.0.1 libsodium
```