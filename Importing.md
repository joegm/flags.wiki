# Importing

This guide will show you how to add a dependency on Arguments in your project.

At the time of writing, Zig's package manager is quite minimal. If this guide appears outdated, please open an issue.

### 1: Add a Dependency in `build.zig.zon`

first go to the [latest release](https://github.com/n0s4/Arguments/releases/latest) and copy **the link** to the source code archive (`.tar.gz` format). Open your project's `build.zig.zon` file and add this:
```zig
.{
    // ...

    .dependencies = .{
        // Copy the link to the source archive here.
        .url = "https://the/link/you/just/copied.tar.gz"
        // Just add this placeholder for now, we'll find out the hash next.
        .hash = "1220XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
    }
}
```

Run `zig build` and Zig will complain: `manifest declares <placeholder> but the fetched package has <actual>`; Copy the actual hash into the `.hash` field of the above entry.

### Add the Module in `build.zig`

Open your project's `build.zig` script and add this:
```zig
pub fn build(b: *std.Build) void {
    // const target = b.standardTargetOptions(.{});
    // const optimize = b.standardOptimizeOption(.{});
    // const exe = b.addExecutable...
    
    const arguments = b.dependency("arguments", .{
        .target = target,
        .optimize = optimize,
    });

    exe.root_module.addImport("arguments", arguments.module("arguments"));

}
```

Verify this is working in your `main.zig` by importing the module however you like:
```zig
const parseArgs = @import("arguments").parse;
```