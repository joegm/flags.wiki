This guide will show you how to add a dependency on Arguments in your project.

At the time of writing, Zig's package manager is quite minimal. If this guide appears outdated, please open an issue.

### Add the Dependency

First go to the [latest release](https://github.com/n0s4/Arguments/releases/latest) and copy **the link** to the source code archive (`.tar.gz` format) then run this command:

```
$ zig fetch --save https://copied/link/vX.Y.Z.tar.gz
```

This should add a dependency entry in your `build.zig.zon`.

### Add the Module in `build.zig`

Open your project's `build.zig` script and add this:

```zig
pub fn build(b: *std.Build) void {
    // const target = b.standardTargetOptions(.{});
    // const optimize = b.standardOptimizeOption(.{});
    // const exe = b.addExecutable(...);
    
    const arguments = b.dependency("arguments", .{
        .target = target,
        .optimize = optimize,
    });

    exe.root_module.addImport("arguments", arguments.module("arguments"));

    // b.installArtifact(exe);
}
```

Verify this is working in your `main.zig` by importing the module however you like:
```zig
const parseArgs = @import("arguments").parse;
```