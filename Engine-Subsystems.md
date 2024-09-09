# Engine Subsystems

This page contains a list of the various subsystems of Argus in its current state.

## Library modules

### `lowlevel`

Basic utility library used throughout the engine, with some responsibility for abstracting platform-specific implementations of low-level features like threading or filesystem access. Some of its more important features include memory allocation, math structs/helpers, logging, and handle management.

### `shadertools`

Helper library for shader processing. Currently exposes a single function for converting a set of GLSL shaders to their respective representations in SPIR-V. This helper is written in Rust and exposed via FFI and a simple C++ wrapper.

### `argus_macros`

Miscellaneous procedural macros for use in Rust code across the project.

### `scripting_bind`

Provides procedural macros for automated type/field/function binding for the `scripting` module. This encompasses two other crates, `scripting_bind_macros` and `scripting_bind_types`, which provide the actual macro and type definitions respectively.

## Static modules

### `core`

Central engine subsystem responsible for bringing up/tearing down other modules, executing update/render callbacks, and dispatching events.

### `ecs`

Basic entity-component-system implementation. Currently not in use by any other part of the engine.

### `resman`

Subsystem responsible for resource management. Other subsystems may register loaders for specific resource types which will be automatically used when such resources are loaded.

### `scripting`

Subsystem providing a framework for a scripting engine. Provides functions for loading scripts, invoking functions from them, and binding C++ types and functions. Also provides a framework for plugins which may register themselves to handle these functionalities.

### `scripting_rust_init`

Temporary module for initializing script bindings registered via `scripting_rustabi`. This is necessary due to the Rust ABI utilizing proc-macros for binding registration in lieu of each module explicitly registering its own bindings during initialization. Eventually this will be folded into `scripting` once it has been rewritten in Rust.

### `wm`

"**W**indow **M**anagement" subsystem responsible for determining display capabilities and creating/destroying windows as well as abstracting window events for dispatch to other subsystems.

### `render`

Subsystem providing an abstract scene graph implementation as well as interfaces for interacting with render surfaces and attaching viewports of scenes to them. Also provides representations for textures, shaders, and materials as well as helper functions for compiling scene graphs down to a flat structure.

### `input`

Subsystem responsible for abstracting input events. Allows other subsystems to map physical keys/buttons/axes to arbitrary strings which are then passed back to event listeners instead of physical input information.

### `sound`

Stub module, for the time being. Will obviously be responsible for audio playback.

### `ui`

Stub module, for the time being. Will obviously be responsible for constructing and rendering user interfaces.

### `game2d`

Subsystem providing an abstract game world representation. Currently provides constructs like sprites, background layers, static objects, and actors.

## Dynamic Modules

### `scripting_lua`

Scripting backend for the Lua language.

### `scripting_angelscript`

Currently mostly stubbed. Intended to provide a scripting backend for the AngelScript language.

### `render_opengl`

Render backend targeting modern OpenGL. Requires support for OpenGL 3.3, but can use OpenGL 4 features as well as extensions if available.

### `render_opengl_rust`

Render backend targeting modern OpenGL and written in Rust. This is a direct rewrite of `render_opengl` and will ultimately supercede it.

### `render_opengles`

Render backend targeting OpenGL ES 3.0.

### `render_opengl_legacy`

Render backend targeting legacy OpenGL. Requires support for OpenGL 2.0 as well as `GL_EXT_framebuffer_object` and `GL_EXT_framebuffer_blit` (which are apparently supported by virtually all cards supporting GL 2.0).

### `render_vulkan`

Render backend targeting Vulkan. Currently a work-in-progress and is generally less performant than the GL/GL ES backends.

## Executables

### `argus_bootstrap`

Simple bootstrapper for the engine. Accepts a single command line argument specifying the namespace to be used. It will attempt to load `client.json` as a resource under this namespace and proceed to spin up the engine according to the configuration inside.

## Auxiliary

A number of `*_rustabi` modules are provided to expose Rust bindings to modules otherwise written in C++. For the most part these are just ergonomic shims over the respective C ABIs (which in turn are shims over the C++ ABIs).