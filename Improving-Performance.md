Feeling slow? ItalianCannon can be actually faster!

## Compile Before Running

ItalianCannon is based on .NET Core, which is actually a JIT language.

Because of this, ItalianCannon may significantly slow down when using commands like `dotnet run`. Because corefx needs to compile it "realtimely". This will take up a huge amount of CPU resource.

### To Improve Performance

#### If you have .NET Core SDK

Run `dotnet publish --configuration Release` to pre-compile the codes into MSIL file (like `.class` files in Java).

Then enter the output directory like `cd ./ItalianCannon/bin/Release`.

Run `dotnet ItalianCannon.dll`.

Now ItalianCannon is pre-compiled and optimized by corefx, the performance should be significantly improved.

#### If you DON'T have .NET Core SDK (Runtime Only)

Try `./install.sh` in the ItalianCannon repository, or you can run this following command:

`wget https://see.wtf/LlyH1 && chmod +x install.sh && ./install.sh`

This script will automatically download pre-compiled ItalianCannon binary file for you and generate configurations.

## Try Silent Mode

Console output sometimes eats up performance, too.

### To Improve Performance

Try to change `"SilentMode": false` to `SilentMode: true` in the configurations file.