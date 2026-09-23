# The Tauri Architecture

<https://tauri.app>

<https://github.com/tauri-apps/tauri>

## Introduction

Tauri is a polyglot and generic toolkit that is very composable and allows engineers to make a wide variety of applications. It is used for building applications for Desktop Computers using a combination of Rust tools and HTML rendered in a Webview. Apps built with Tauri can ship with any number of pieces of an optional JS API / Rust API so that webviews can control the system via message passing. In fact, developers can extend the default API with their own functionality and bridge the Webview and Rust-based backend easily.

Tauri apps can have custom menus and have tray-type interfaces. They can be updated, and are managed by the user's operating system as expected. They are very small, because they use the OS's webview. They do not ship a runtime, since the final binary is compiled from Rust. This makes the reversing of Tauri apps not a trivial task.

## What Tauri is NOT

- Tauri is not a lightweight kernel wrapper...instead it directly uses [WRY](#wry) and [TAO](#tao) to do the heavy-lifting in making system calls to the OS.
- Tauri is not a VM or virtualized environment...instead it is an application toolkit that allows making Webview OS applications.

## Major Components

The following section briefly describes the roles of the various parts of Tauri.

### Runtime Architecture

How a running app talks to the OS: the webview only ever reaches the operating system through
IPC into the `tauri` core crate, which delegates windowing and rendering to the runtime
abstraction rather than talking to WRY/TAO or the OS directly.

```mermaid
flowchart TB
  subgraph FE["Frontend — Webview"]
    APP["Your web app<br/>HTML / CSS / JS framework"]
    JSAPI["@tauri-apps/api<br/>TS/JS IPC bindings"]
    APP --> JSAPI
  end

  subgraph CORE["Tauri Core — crates/tauri"]
    CMD["Commands and events<br/>#[tauri::command]"]
    STATE["App state, menus,<br/>tray, updater"]
    GEN["tauri-macros / tauri-codegen<br/>(compile-time: reads tauri.conf.json)"]
  end

  subgraph RT["Runtime layer"]
    RUNTIME["tauri-runtime<br/>(abstract trait)"]
    WRYIMPL["tauri-runtime-wry"]
  end

  subgraph EXT["Upstream crates"]
    WRY["WRY<br/>webview abstraction"]
    TAO["TAO<br/>windowing, menus, tray"]
  end

  subgraph OS["Operating system"]
    WEBVIEW["Native webview<br/>WebView2 / WKWebView / WebKitGTK"]
    WINDOW["Native window and shell"]
  end

  PLUGIN["tauri-plugin SDK<br/>fs · shell · sql · stronghold …"]

  JSAPI <-->|"IPC message passing"| CMD
  GEN -.->|generates| CMD
  CMD --> STATE
  PLUGIN -.->|extends| CMD
  STATE --> RUNTIME
  RUNTIME --> WRYIMPL
  WRYIMPL --> WRY
  WRYIMPL --> TAO
  WRY --> WEBVIEW
  TAO --> WINDOW
```

Solid arrows are calls/data flow at runtime; dashed arrows are compile-time generation or
optional extension.

### Crate Dependency Graph

The diagram above shows workflow; this one shows the actual Cargo build graph &mdash; every
`tauri-*` entry read out of each crate's own `Cargo.toml`. An arrow means "depends on": solid
for a normal `[dependencies]` entry, dashed for `[build-dependencies]` or an optional feature
flag.

```mermaid
flowchart TD
  subgraph FOUNDATION["Foundation"]
    UTILS["tauri-utils"]
  end

  subgraph RUNTIMEGRP["Runtime abstraction"]
    RUNTIME["tauri-runtime"]
    WRY["tauri-runtime-wry"]
  end

  subgraph CODEGENGRP["Codegen chain"]
    CODEGEN["tauri-codegen"]
    MACROS["tauri-macros"]
    BUILD["tauri-build"]
  end

  subgraph COREGRP["Core"]
    TAURI["tauri"]
  end

  subgraph RELEASEGRP["Build & release tooling"]
    MACOSSIGN["tauri-macos-sign"]
    BUNDLER["tauri-bundler"]
    CLI["tauri-cli"]
  end

  subgraph PLUGINGRP["Plugin SDK"]
    PLUGIN["tauri-plugin"]
  end

  subgraph STANDALONE["No workspace dependencies"]
    DRIVER["tauri-driver"]
    SCHEMAGEN["tauri-schema-generator"]
    SCHEMAWORKER["tauri-schema-worker"]
  end

  RUNTIME --> UTILS
  WRY --> RUNTIME
  WRY --> UTILS

  CODEGEN --> UTILS
  MACROS --> CODEGEN
  MACROS --> UTILS
  BUILD -.->|optional| CODEGEN
  BUILD --> UTILS

  PLUGIN --> UTILS

  BUNDLER --> UTILS
  BUNDLER --> MACOSSIGN
  CLI --> BUNDLER
  CLI --> UTILS
  CLI --> MACOSSIGN

  TAURI --> RUNTIME
  TAURI --> MACROS
  TAURI --> UTILS
  TAURI -.->|"optional, default feature"| WRY
  TAURI -.->|build-dependency| BUILD
  TAURI -.->|build-dependency| UTILS

  SCHEMAGEN -.->|build-dependency| UTILS

  classDef foundation fill:#F6C89A,stroke:#B5651D,color:#3A1F00;
  classDef core fill:#FFE49B,stroke:#B8860B,color:#3A2A00;
  class UTILS foundation;
  class TAURI core;
```

`tauri-driver` and `tauri-schema-worker` have no workspace dependencies at all &mdash; both talk
to the rest of Tauri only over a wire protocol (WebDriver, HTTP) rather than at compile time.
Two edges are left off on purpose: `tauri-utils` and `tauri` (core) each declare `tauri = {
workspace = true }` under `[dev-dependencies]`, purely so their own doctests can compile against
the real `tauri` crate; drawn as real edges they'd read as a dependency cycle, which the actual
build graph doesn't have.

### Tauri Core [STABLE RUST]

#### [tauri](https://github.com/tauri-apps/tauri/tree/dev/crates/tauri)

This is the major crate that holds everything together. It brings the runtimes, macros, utilities and API into one final product. It reads the `tauri.conf.json` file at compile time in order to bring in features and undertake actual configuration of the app (and even the `Cargo.toml` file in the project's folder). It handles script injection (for polyfills / prototype revision) at runtime, hosts the API for systems interaction, and even manages updating.

Code path &mdash; a command invocation from the webview, file paths relative to the repo root:

```mermaid
flowchart TD
  JS["Webview: invoke('cmd', payload)<br/>@tauri-apps/api"]
  PROTO["crates/tauri/src/ipc/protocol.rs<br/>get() / handle_ipc_message()"]
  PARSE["crates/tauri/src/ipc/protocol.rs<br/>parse_invoke_request()"]
  INVOKE["crates/tauri/src/ipc/mod.rs<br/>Invoke / InvokeResolver"]
  MANAGER["crates/tauri/src/manager/mod.rs<br/>AppManager::run_invoke_handler()"]
  HANDLER["crates/tauri/src/app.rs<br/>Builder::invoke_handler closure<br/>(built by generate_handler!)"]
  CMDARG["crates/tauri/src/ipc/command.rs<br/>CommandItem / CommandArg deserialize"]
  USERFN["Your #[tauri::command] fn<br/>(app crate)"]
  RESOLVE["crates/tauri/src/ipc/mod.rs<br/>InvokeResolver::resolve()"]
  CALLBACK["crates/tauri/src/ipc/format_callback.rs<br/>format_callback()"]
  BACK["Response delivered back to the webview"]

  JS -->|"ipc:// request<br/>(protocol wired in by tauri-runtime-wry)"| PROTO
  PROTO --> PARSE
  PARSE --> INVOKE
  INVOKE --> MANAGER
  MANAGER --> HANDLER
  HANDLER --> CMDARG
  CMDARG --> USERFN
  USERFN --> RESOLVE
  RESOLVE --> CALLBACK
  CALLBACK --> BACK
  BACK -.->|resolves the JS promise| JS
```

#### [tauri-build](https://github.com/tauri-apps/tauri/tree/dev/crates/tauri-build)

Apply the macros at build-time in order to rig some special features needed by `cargo`.

Code path &mdash; what runs inside a project's `build.rs`:

```mermaid
flowchart TD
  BUILDRS["Your app's build.rs<br/>tauri_build::build() / try_build()"]
  ENTRY["crates/tauri-build/src/lib.rs<br/>try_build()"]
  CFG["crates/tauri-utils/src/config/parse.rs<br/>read_from() → parses tauri.conf.json"]
  MANIFEST["crates/tauri-build/src/manifest.rs<br/>check() — validates Cargo.toml deps"]
  ACL["crates/tauri-build/src/acl.rs<br/>build() — resolves capabilities/ACL"]
  CODEGEN["crates/tauri-build/src/codegen/context.rs<br/>CodegenContext::try_build()<br/>(optional, codegen feature)"]
  MOBILE["crates/tauri-build/src/mobile.rs<br/>generate_gradle_files()"]
  VC["crates/tauri-build/src/static_vcruntime.rs<br/>(Windows only)"]
  CARGO["cargo:rustc-env / cargo:rerun-if-changed<br/>→ feeds crates/tauri compilation"]

  BUILDRS --> ENTRY
  ENTRY --> CFG
  CFG --> MANIFEST
  MANIFEST --> ACL
  ACL --> CODEGEN
  ENTRY -.->|Android/iOS target| MOBILE
  ENTRY -.->|Windows target| VC
  CODEGEN --> CARGO
  MOBILE --> CARGO
  VC --> CARGO
```

#### [tauri-codegen](https://github.com/tauri-apps/tauri/tree/dev/crates/tauri-codegen)

- Embed, hash, and compress assets, including icons for the app as well as the system-tray.
- Parse `tauri.conf.json` at compile time and generate the Config struct.

Code path &mdash; generating the compile-time `Context`:

```mermaid
flowchart TD
  MACRO["tauri::generate_context!()<br/>crates/tauri-macros/src/context.rs<br/>(or tauri-build's codegen feature)"]
  ENTRY["crates/tauri-codegen/src/context.rs<br/>ContextData / context_codegen()"]
  ASSETS["crates/tauri-codegen/src/embedded_assets.rs<br/>EmbeddedAssets — walks, compresses, embeds dist/"]
  HASH["crates/tauri-codegen/src/vendor/blake3_reference.rs<br/>content hashing for CSP integrity"]
  IMG["crates/tauri-codegen/src/image.rs<br/>processes app / tray icons"]
  TOKENS["Generated TokenStream:<br/>a Context::new(...) literal"]
  COMPILE["Spliced back into the caller's<br/>generate_context!() call site"]

  MACRO --> ENTRY
  ENTRY --> ASSETS
  ASSETS --> HASH
  ENTRY --> IMG
  ASSETS --> TOKENS
  IMG --> TOKENS
  TOKENS --> COMPILE
```

#### [tauri-macros](https://github.com/tauri-apps/tauri/tree/dev/crates/tauri-macros)

Create macros for the context, handler, and commands by leveraging the `tauri-codegen` crate.

Code path &mdash; what each macro expands into:

```mermaid
flowchart TD
  CMDATTR["#[tauri::command] on a fn"]
  CMDMOD["crates/tauri-macros/src/command/mod.rs<br/>+ wrapper.rs — wraps fn as a command handler"]
  GENH["tauri::generate_handler![cmd1, cmd2, ...]"]
  HANDLERMOD["crates/tauri-macros/src/command/handler.rs<br/>builds the invoke_handler dispatch closure"]
  GENCTX["tauri::generate_context!()"]
  CTXMOD["crates/tauri-macros/src/context.rs<br/>calls tauri-codegen::context_codegen()"]
  OTHER["#[mobile_entry_point], menu!, default_runtime, include_image!<br/>crates/tauri-macros/src/{mobile,menu,runtime}.rs"]
  OUT["Plain Rust tokens,<br/>compiled straight into the app binary"]

  CMDATTR --> CMDMOD --> OUT
  GENH --> HANDLERMOD --> OUT
  CMDMOD -.->|referenced by| HANDLERMOD
  GENCTX --> CTXMOD --> OUT
  OTHER --> OUT
```

#### [tauri-runtime](https://github.com/tauri-apps/tauri/tree/dev/crates/tauri-runtime)

This is the glue layer between tauri itself and lower level webview libraries.

Code path &mdash; the trait contract, and who depends on / implements it:

```mermaid
flowchart TD
  RTRAIT["crates/tauri-runtime/src/lib.rs<br/>trait Runtime&lt;T&gt; / RuntimeHandle"]
  WD["crates/tauri-runtime/src/lib.rs<br/>trait WebviewDispatch&lt;T&gt;"]
  WIND["crates/tauri-runtime/src/lib.rs<br/>trait WindowDispatch&lt;T&gt;"]
  WVTYPES["crates/tauri-runtime/src/webview.rs<br/>PendingWebview / WebviewAttributes / DetachedWebview"]
  WINTYPES["crates/tauri-runtime/src/window.rs<br/>WindowEvent, window builder types"]
  GEOM["crates/tauri-runtime/src/dpi.rs, monitor.rs<br/>shared geometry / monitor types"]
  CORE["crates/tauri/src/app.rs, manager/mod.rs<br/>App&lt;R: Runtime&gt;, AppManager&lt;R&gt;"]
  IMPL["crates/tauri-runtime-wry/src/lib.rs<br/>Wry&lt;T&gt;, WryWebviewDispatcher, WryWindowDispatcher"]

  RTRAIT --> CORE
  WD --> CORE
  WIND --> CORE
  WVTYPES --> CORE
  WINTYPES --> CORE
  GEOM --> CORE
  IMPL -.->|implements| RTRAIT
  IMPL -.->|implements| WD
  IMPL -.->|implements| WIND
```

This crate defines the contract only &mdash; it has no event loop and no OS calls of its own; `tauri` (core) is generic over it, and `tauri-runtime-wry` is what actually implements it.

#### [tauri-runtime-wry](https://github.com/tauri-apps/tauri/tree/dev/crates/tauri-runtime-wry)

This crate opens up direct systems-level interactions specifically for WRY, such as printing, monitor detection, and other windowing related tasks. `tauri-runtime` implementation for WRY.

Code path &mdash; from `Wry` to a live window, and back into `tauri` core's IPC handler:

```mermaid
flowchart TD
  WRY["crates/tauri-runtime-wry/src/lib.rs<br/>struct Wry&lt;T&gt;"]
  IMPLRT["impl Runtime&lt;T&gt; for Wry&lt;T&gt;<br/>(lib.rs)"]
  WVDISP["WryWebviewDispatcher<br/>impl WebviewDispatch&lt;T&gt; (lib.rs)"]
  WINDISP["WryWindowDispatcher<br/>impl WindowDispatch&lt;T&gt; (lib.rs)"]
  IPCWIRE["create_ipc_handler()<br/>crates/tauri-runtime-wry/src/lib.rs<br/>wires wry's with_ipc_handler()"]
  PROTO["crates/tauri/src/ipc/protocol.rs<br/>message_handler() (from tauri core)"]
  WINOS["crates/tauri-runtime-wry/src/window/{macos,windows,linux}.rs<br/>per-OS window glue"]
  MON["crates/tauri-runtime-wry/src/monitor/*.rs<br/>crates/tauri-runtime-wry/src/dialog/*.rs"]
  RUNLOOP["fn run_return()<br/>crates/tauri-runtime-wry/src/lib.rs<br/>drives TAO's event loop"]
  EVENTS["RunEvent&lt;T&gt; delivered to<br/>App::run() callback (crates/tauri/src/app.rs)"]

  WRY --> IMPLRT
  WRY --> WVDISP
  WRY --> WINDISP
  WVDISP --> IPCWIRE
  IPCWIRE -->|"ipc_handler ="| PROTO
  WINDISP --> WINOS
  WRY --> MON
  IMPLRT --> RUNLOOP
  RUNLOOP --> EVENTS
```

#### [tauri-utils](https://github.com/tauri-apps/tauri/tree/dev/crates/tauri-utils)

This is common code that is reused in many places and offers useful utilities like parsing configuration files, detecting platform triples, injecting the CSP, and managing assets.

Code path &mdash; `tauri-utils` has no single call path; it's a hub crate other crates pull shared logic from:

```mermaid
flowchart TD
  CFGPARSE["crates/tauri-utils/src/config/parse.rs<br/>read_from() / parse() → tauri.conf.json"]
  CFGSTRUCT["crates/tauri-utils/src/config.rs<br/>struct Config"]
  ACL["crates/tauri-utils/src/acl/*.rs<br/>capability/permission schema<br/>+ resolved.rs::get_permissions()"]
  PLATFORM["crates/tauri-utils/src/platform.rs<br/>Target, current_exe(), resource_dir()"]
  ASSETSTRAIT["crates/tauri-utils/src/assets.rs<br/>trait Assets"]
  HTML["crates/tauri-utils/src/html.rs<br/>crates/tauri-utils/src/pattern/isolation.rs<br/>CSP / script-injection helpers"]

  BUILD["crates/tauri-build<br/>try_build()"]
  CLI["crates/tauri-cli"]
  CORE["crates/tauri<br/>App / AppManager"]
  BUILDACL["crates/tauri-build/src/acl.rs<br/>build()"]
  AUTHORITY["crates/tauri/src/ipc/authority.rs<br/>runtime permission enforcement"]
  EMBEDDED["crates/tauri-codegen/src/embedded_assets.rs<br/>EmbeddedAssets"]
  PROTOCORE["crates/tauri/src/protocol/*.rs"]

  CFGPARSE --> CFGSTRUCT
  CFGSTRUCT --> BUILD
  CFGSTRUCT --> CLI
  CFGSTRUCT --> CORE

  ACL --> BUILDACL
  ACL --> AUTHORITY

  PLATFORM --> BUILD
  PLATFORM --> CLI
  PLATFORM --> CORE

  ASSETSTRAIT -.->|implemented by| EMBEDDED

  HTML --> PROTOCORE
```

### Tauri Tooling

#### [@tauri-apps/api](https://github.com/tauri-apps/tauri/tree/dev/packages/api) [TS -> JS]

A TypeScript library that creates `cjs` and `esm` JavaScript endpoints for you to import into your Frontend framework so that the Webview can call and listen to backend activity. We also ship the pure TypeScript, because for some frameworks this is more optimal. It uses the message passing of webviews to their hosts.

Code path &mdash; from a frontend import down to the injected IPC bridge:

```mermaid
flowchart TD
  USERCODE["Your frontend code<br/>import { invoke } from '@tauri-apps/api/core'"]
  MODULES["packages/api/src/{app,event,window,webview,menu,tray,path,image,dpi}.ts<br/>typed wrappers that call invoke() for their own commands"]
  CORETS["packages/api/src/core.ts<br/>invoke()"]
  INDEX["packages/api/src/index.ts<br/>re-exports the public surface"]
  INTERNALS["window.__TAURI_INTERNALS__.invoke(cmd, args, options)<br/>injected at runtime by tauri core<br/>(crates/tauri/src/ipc/protocol.rs)"]
  MOCKS["packages/api/src/mocks.ts<br/>test-time replacement for __TAURI_INTERNALS__"]

  INDEX --> CORETS
  USERCODE --> MODULES --> CORETS
  USERCODE --> CORETS
  CORETS --> INTERNALS
  MOCKS -.->|replaces, in tests| INTERNALS
```

`__TAURI_INTERNALS__.invoke()` is where this package's job ends and the tauri core code path (see the `tauri` diagram above) takes over.

#### [bundler](https://github.com/tauri-apps/tauri/tree/dev/crates/tauri-bundler) [RUST / SHELL]

The bundler is a library that builds a Tauri App for the platform triple it detects / is told. At the moment it currently supports macOS, Windows and Linux - but in the near future will support mobile platforms as well. May be used outside of Tauri projects.

Code path &mdash; from `tauri build` to platform installers:

```mermaid
flowchart TD
  CALL["crates/tauri-cli/src/bundle.rs<br/>command() → tauri_bundler::bundle_project(&settings)"]
  SETTINGS["crates/tauri-bundler/src/bundle/settings.rs<br/>Settings / SettingsBuilder"]
  ENTRY["crates/tauri-bundler/src/bundle.rs<br/>bundle_project()"]
  PATCH["patch_binary()<br/>crates/tauri-bundler/src/bundle.rs<br/>embeds a bundle-type marker into the binary"]
  MACOS["crates/tauri-bundler/src/bundle/macos/{app,dmg,ios}.rs"]
  WINDOWS["crates/tauri-bundler/src/bundle/windows/{msi,nsis,sign}.rs"]
  LINUX["crates/tauri-bundler/src/bundle/linux/{deb,rpm,appimage}.rs"]
  UPDATER["crates/tauri-bundler/src/bundle/updater_bundle.rs<br/>wraps bundles for the updater"]
  OUT["Bundle { package_type, bundle_paths }<br/>.app / .dmg / .msi / .deb / .AppImage"]

  SETTINGS --> CALL --> ENTRY --> PATCH
  PATCH -->|macOS target| MACOS
  PATCH -->|Windows target| WINDOWS
  PATCH -->|Linux target| LINUX
  MACOS --> OUT
  WINDOWS --> OUT
  LINUX --> OUT
  OUT --> UPDATER
```

#### [@tauri-apps/cli](https://github.com/tauri-apps/tauri/tree/dev/packages/cli) [JS]

It is a wrapper around [tauri-cli](https://github.com/tauri-apps/tauri/blob/dev/crates/tauri-cli) using [napi-rs](https://github.com/napi-rs/napi-rs) to produce NPM packages for each platform.

Code path &mdash; from the `tauri` npm binary to the Rust CLI:

```mermaid
flowchart TD
  NPM["pnpm/npm/yarn tauri &lt;command&gt;"]
  TAURIJS["packages/cli/tauri.js<br/>packages/cli/main.js"]
  INDEXJS["packages/cli/index.js<br/>loads the prebuilt native .node binary<br/>(one per platform, via napi-rs)"]
  LIBRS["packages/cli/src/lib.rs<br/>#[napi] pub fn run(args, bin_name, callback)"]
  TAURICLI["tauri_cli::try_run(args, bin_name)<br/>crates/tauri-cli/src/lib.rs"]

  NPM --> TAURIJS --> INDEXJS --> LIBRS
  LIBRS -->|spawned on its own thread| TAURICLI
  TAURICLI -.->|"result via ThreadsafeFunction callback"| LIBRS
```

#### [tauri-cli](https://github.com/tauri-apps/tauri/tree/dev/crates/tauri-cli) [RUST]

This rust executable provides the full interface to all of the required activities for which the CLI is required. It will run on macOS, Windows, and Linux.

Code path &mdash; command dispatch from the CLI entry point:

```mermaid
flowchart TD
  MAIN["crates/tauri-cli/src/main.rs"]
  TRYRUN["crates/tauri-cli/src/lib.rs<br/>try_run() — parses Cli / Commands"]
  DEV["Commands::Dev →<br/>crates/tauri-cli/src/dev.rs::command()"]
  BUILD["Commands::Build →<br/>crates/tauri-cli/src/build.rs::command()"]
  BUNDLE["Commands::Bundle →<br/>crates/tauri-cli/src/bundle.rs::command()<br/>(see the bundler diagram above)"]
  INIT["Commands::Init →<br/>crates/tauri-cli/src/init.rs::command()"]
  ICON["Commands::Icon →<br/>crates/tauri-cli/src/icon.rs::command()"]
  SIGNER["Commands::Signer →<br/>crates/tauri-cli/src/signer/*.rs"]
  MOBILE["Commands::Android / Ios →<br/>crates/tauri-cli/src/mobile/*.rs"]
  INTERFACE["crates/tauri-cli/src/interface/rust.rs<br/>AppInterface — drives cargo build/run"]
  DEVSERVER["crates/tauri-cli/src/dev/builtin_dev_server.rs<br/>serves the frontend when no devUrl is configured"]

  MAIN --> TRYRUN
  TRYRUN --> DEV
  TRYRUN --> BUILD
  TRYRUN --> BUNDLE
  TRYRUN --> INIT
  TRYRUN --> ICON
  TRYRUN --> SIGNER
  TRYRUN --> MOBILE
  DEV --> INTERFACE
  DEV --> DEVSERVER
  BUILD --> INTERFACE
  BUILD --> BUNDLE
```

#### [create-tauri-app](https://github.com/tauri-apps/create-tauri-app) [JS]

This is a toolkit that will enable engineering teams to rapidly scaffold out a new tauri-apps project using the frontend framework of their choice (as long as it has been configured).

Code path &mdash; `create-tauri-app` lives in its own repository
([tauri-apps/create-tauri-app](https://github.com/tauri-apps/create-tauri-app)), not this one,
so there's no source path here to point at; the diagram below marks that boundary and shows
where this repository's code takes back over:

```mermaid
flowchart TD
  EXT["npm create tauri-app<br/>tauri-apps/create-tauri-app (separate repository)"]
  TEMPLATES["Prompts: framework, language, package manager"]
  SCAFFOLD["Project scaffolded on disk:<br/>src-tauri/ (Cargo.toml, tauri.conf.json, src/main.rs)<br/>+ the chosen frontend framework's files"]
  HANDOFF["pnpm tauri dev"]
  DEVCMD["crates/tauri-cli/src/dev.rs::command()<br/>(see the tauri-cli diagram above)"]

  EXT --> TEMPLATES --> SCAFFOLD --> HANDOFF --> DEVCMD
```

### Workspace Layout

Two workspaces meet in the middle: an npm workspace under `packages/` for JS tooling, and a
Cargo workspace under `crates/` for everything that compiles into the app.

```mermaid
flowchart LR
  CTA["create-tauri-app<br/>project scaffolding"]

  subgraph JS["packages/ — npm workspace"]
    CLIJS["@tauri-apps/cli"]
    APIJS["@tauri-apps/api"]
  end

  subgraph RS["crates/ — Cargo workspace"]
    CLIRS["tauri-cli"]
    BUNDLER["tauri-bundler"]
    TAURI["tauri<br/>core crate"]
    BUILD["tauri-build"]
    UTILS["tauri-utils"]
    RUNTIME["tauri-runtime<br/>tauri-runtime-wry"]
  end

  OUT["Compiled app<br/>.app / .exe / .AppImage / .msi"]

  CTA --> CLIJS
  CLIJS -->|"napi-rs binding"| CLIRS
  CLIRS --> BUNDLER
  CLIRS -.->|"reads Cargo.toml"| TAURI
  TAURI --> BUILD
  TAURI --> UTILS
  TAURI --> RUNTIME
  APIJS <-->|"IPC bindings for"| TAURI
  BUNDLER --> OUT
```

Also in the Cargo workspace, orbiting `tauri` but left off the diagram above to keep it
readable: `tauri-driver`, `tauri-macos-sign`, `tauri-schema-generator`, `tauri-schema-worker`,
and `tauri-plugin` &mdash; see [Supporting Crates](#supporting-crates) below for what each one
does and its code path.

## Supporting Crates

Smaller crates in the Cargo workspace that support Tauri Core and its tooling but aren't part
of the app's own runtime.

#### [tauri-driver](https://github.com/tauri-apps/tauri/tree/dev/crates/tauri-driver) [RUST]

A cross-platform [WebDriver](https://www.w3.org/TR/webdriver/) intermediary node for testing
Tauri apps end-to-end. A WebDriver client connects to `tauri-driver`, which spawns and forwards
requests to the platform-native driver (`msedgedriver.exe` on Windows, `WebKitWebDriver` on
Linux) behind the scenes.

Code path:

```mermaid
flowchart TD
  CLIARGS["crates/tauri-driver/src/cli.rs<br/>Args — native port, tauri-driver port, ..."]
  MAIN["crates/tauri-driver/src/main.rs<br/>fn main()"]
  NATIVE["crates/tauri-driver/src/webdriver.rs<br/>native() — spawns the platform WebDriver<br/>msedgedriver.exe / WebKitWebDriver"]
  RUN["crates/tauri-driver/src/server.rs<br/>run() — starts the intermediary HTTP server"]
  MAP["crates/tauri-driver/src/server.rs<br/>map_capabilities() — rewrites W3C capabilities<br/>for the native driver"]
  FORWARD["crates/tauri-driver/src/server.rs<br/>forward_to_native_driver()"]
  CLIENT["WebDriver test client<br/>e.g. selenium / webdriverio"]

  CLIARGS --> MAIN
  MAIN --> NATIVE
  MAIN --> RUN
  CLIENT -->|"WebDriver /session requests"| RUN
  RUN --> MAP --> FORWARD
  FORWARD -->|forwarded request| NATIVE
```

#### [tauri-macos-sign](https://github.com/tauri-apps/tauri/tree/dev/crates/tauri-macos-sign) [RUST]

A standalone helper for macOS/iOS code signing &mdash; keychain setup, certificate handling,
and Apple notarization &mdash; used by the bundler and the iOS build pipeline without shelling
out to Xcode wrapper scripts.

Code path:

```mermaid
flowchart TD
  BUNDLECALL["crates/tauri-bundler/src/bundle/macos/sign.rs<br/>keychain() / sign() / try_sign()"]
  IOSCALL["crates/tauri-cli/src/mobile/ios/{mod,build}.rs"]
  KEYCHAIN["crates/tauri-macos-sign/src/keychain.rs<br/>Keychain::with_certificate() / with_signing_identity()"]
  IDENTITY["crates/tauri-macos-sign/src/keychain/identity.rs<br/>resolves the signing identity"]
  CERT["crates/tauri-macos-sign/src/certificate.rs<br/>generate_self_signed()"]
  PROFILE["crates/tauri-macos-sign/src/provisioning_profile.rs<br/>ProvisioningProfile"]
  SIGN["crates/tauri-macos-sign/src/keychain.rs<br/>Keychain::sign()"]
  NOTARIZE["crates/tauri-macos-sign/src/lib.rs<br/>notarize() / notarize_without_stapling()"]
  OUT["Signed & notarized .app / .ipa"]

  BUNDLECALL --> KEYCHAIN
  IOSCALL --> KEYCHAIN
  KEYCHAIN --> IDENTITY
  KEYCHAIN -.->|no identity given| CERT
  KEYCHAIN --> PROFILE
  KEYCHAIN --> SIGN --> OUT
  SIGN --> NOTARIZE --> OUT
```

#### [tauri-schema-generator](https://github.com/tauri-apps/tauri/tree/dev/crates/tauri-schema-generator) [RUST]

Publishes the JSON Schemas for `tauri.conf.json` and the ACL (capability / permission / scope)
files. The binary target itself is a no-op &mdash; all the work happens in its `build.rs`,
which derives each schema straight from the real Rust types.

Code path:

```mermaid
flowchart TD
  BUILDRS["crates/tauri-schema-generator/build.rs<br/>fn main()"]
  CFGSCHEMA["schemars::schema_for!(Config)<br/>Config derives JsonSchema in<br/>crates/tauri-utils/src/config.rs"]
  ACLSCHEMA["schemars::schema_for!(Capability / Permission / Scopes)<br/>crates/tauri-utils/src/acl/*.rs"]
  WRITE["write_if_changed()<br/>→ crates/tauri-schema-generator/schemas/*.schema.json"]
  CLICOPY["crates/tauri-cli/config.schema.json<br/>copied for the CLI to bundle/reference"]
  BIN["crates/tauri-schema-generator/src/main.rs<br/>fn main() {} — placeholder binary target"]

  BUILDRS --> CFGSCHEMA --> WRITE
  BUILDRS --> ACLSCHEMA --> WRITE
  WRITE --> CLICOPY
  BIN -.->|drives compilation of| BUILDRS
```

#### [tauri-schema-worker](https://github.com/tauri-apps/tauri/tree/dev/crates/tauri-schema-worker) [RUST / WASM]

A Cloudflare Worker (axum, compiled to WASM via the `worker` crate) that serves
`schema.tauri.app`, resolving a requested Tauri version to the matching schema file generated
by `tauri-schema-generator` and caching the result.

Code path:

```mermaid
flowchart TD
  REQ["GET schema.tauri.app/config[/version]"]
  ENTRY["crates/tauri-schema-worker/src/lib.rs<br/>#[worker::event(fetch)] main()"]
  ROUTER["crates/tauri-schema-worker/src/lib.rs<br/>router() — axum Router"]
  CFGROUTER["crates/tauri-schema-worker/src/config.rs<br/>router() — /config, /config/latest,<br/>/config/stable, /config/next, /config/{version}"]
  RESOLVE["crates/tauri-schema-worker/src/config.rs<br/>stable_version() / crate_releases()<br/>queries crates.io for the tauri crate"]
  CACHE["crates/tauri-schema-worker/src/config.rs<br/>schema_file_for_version() — Cloudflare Cache API"]
  GITHUB["raw.githubusercontent.com/tauri-apps/tauri/...<br/>crates/tauri-schema-generator/schemas/config.schema.json"]
  RESP["JSON schema response"]

  REQ --> ENTRY --> ROUTER --> CFGROUTER --> RESOLVE --> CACHE
  CACHE -->|cache miss| GITHUB --> RESP
  CACHE -->|cache hit| RESP
```

#### [tauri-plugin](https://github.com/tauri-apps/tauri/tree/dev/crates/tauri-plugin) [RUST]

The build-time toolkit third-party plugin authors use in their own crate's `build.rs`,
mirroring what `tauri-build` does for the app itself: it validates Tauri plugin conventions,
generates ACL permissions/schema/docs for the plugin's commands, and wires up its Android/iOS
projects.

Code path:

```mermaid
flowchart TD
  PLUGINBUILDRS["A plugin crate's own build.rs<br/>tauri_plugin::Builder::new(COMMANDS).build()"]
  ENTRY["crates/tauri-plugin/src/build/mod.rs<br/>Builder::try_build()"]
  CONVENTIONS["Checks CARGO_PKG_NAME / CARGO_MANIFEST_LINKS<br/>against Tauri plugin conventions"]
  AUTOGEN["acl::build::autogenerate_command_permissions()<br/>→ permissions/autogenerated/commands/"]
  DEFINE["acl::build::define_permissions('./permissions/**/*.*', ...)"]
  SCHEMA["acl::schema::generate_permissions_schema()<br/>+ acl::build::generate_docs()"]
  ALLOWED["tauri_utils::acl::build::generate_allowed_commands()"]
  MOBILE["crates/tauri-plugin/src/build/mobile.rs<br/>mobile::setup(android_path, ios_path)"]
  RUNTIME["crates/tauri-plugin/src/runtime.rs<br/>reserved — plugins use tauri::plugin at runtime"]
  CONSUMED["Consumed by crates/tauri/src/plugin.rs<br/>when the app registers the plugin"]

  PLUGINBUILDRS --> ENTRY --> CONVENTIONS
  CONVENTIONS --> AUTOGEN --> DEFINE --> SCHEMA --> ALLOWED
  ENTRY --> MOBILE
  ALLOWED --> CONSUMED
  RUNTIME -.-> CONSUMED
```

# External Crates

The Tauri-Apps organisation maintains two "upstream" crates from Tauri, namely TAO for creating and managing application windows, and WRY for interfacing with the Webview that lives within the window.

## [TAO](https://github.com/tauri-apps/tao)

Cross-platform application window creation library in Rust that supports all major platforms like Windows, macOS, Linux, iOS and Android. Written in Rust, it is a fork of [winit](https://github.com/rust-windowing/winit) that we have extended for our own needs like menu bar and system tray.

## [WRY](https://github.com/tauri-apps/wry)

WRY is a cross-platform WebView rendering library in Rust that supports all major desktop platforms like Windows, macOS, and Linux.
Tauri uses WRY as the abstract layer responsible to determine which webview is used (and how interactions are made).

# Additional tooling

## [tauri-action](https://github.com/tauri-apps/tauri-action)

This is a github workflow that builds tauri binaries for all platforms. It is not the fastest out there, but it gets the job done and is highly configurable. Even allowing you to create a (very basic) tauri app even if tauri is not setup.

`tauri-action` lives in its own repository
([tauri-apps/tauri-action](https://github.com/tauri-apps/tauri-action)), so there's no source
path here to point at; the diagram below shows the boundary and where it hands off into this
repository's own tooling:

```mermaid
flowchart TD
  YML[".github/workflows/*.yml<br/>in a consumer's own repository"]
  ACTION["tauri-apps/tauri-action<br/>(separate repository, not vendored here)"]
  INSTALL["Installs Node + Rust toolchains,<br/>then runs npm/pnpm/yarn install"]
  CLI["tauri build<br/>→ @tauri-apps/cli → tauri-cli<br/>(see the tauri-cli diagram above)"]
  BUNDLE["tauri-bundler output:<br/>.app / .dmg / .msi / .deb / .AppImage<br/>(see the bundler diagram above)"]
  RELEASE["Uploads the bundles to a GitHub Release"]

  YML --> ACTION --> INSTALL --> CLI --> BUNDLE --> RELEASE
```

## [create-pull-request](https://github.com/tauri-apps/create-pull-request)

Because this is a very risky (potentially destructive) github action, we forked it in order to have strong guarantees that the code we think is running is actually the code that is running.

This is a pinned, audited fork &mdash; it isn't part of Tauri's own build or runtime code path
at all, it's CI infrastructure the `tauri-apps` org's own workflows depend on:

```mermaid
flowchart TD
  UPSTREAM["peter-evans/create-pull-request<br/>original upstream Action"]
  FORK["tauri-apps/create-pull-request<br/>pinned, audited fork — separate repository"]
  WORKFLOW[".github/workflows/*.yml across tauri-apps repos<br/>e.g. automated dependency bumps"]
  PR["Opens a pull request<br/>from a known, verified code path"]

  UPSTREAM -.->|forked & pinned for<br/>supply-chain guarantees| FORK
  WORKFLOW --> FORK --> PR
```

## [vue-cli-plugin-tauri](https://github.com/tauri-apps/vue-cli-plugin-tauri)

This plugin allows you to very quickly install tauri in a vue-cli project.

Also its own repository, with no source here &mdash; shown the same way, as a boundary handing
off into this repo's tooling once it's done scaffolding:

```mermaid
flowchart TD
  VUECLI["vue add tauri<br/>inside an existing Vue CLI project"]
  PLUGIN["vue-cli-plugin-tauri<br/>separate repository, not vendored here"]
  INSTALLDEP["Adds @tauri-apps/cli and @tauri-apps/api<br/>to the project's package.json"]
  SCAFFOLD["Generates src-tauri/<br/>Cargo.toml, tauri.conf.json, src/main.rs"]
  VUECMD["Adds vue-cli-service tauri:build /<br/>tauri:serve commands"]
  HANDOFF["Those commands shell out to tauri-cli<br/>(see the tauri-cli diagram above)"]

  VUECLI --> PLUGIN --> INSTALLDEP
  PLUGIN --> SCAFFOLD
  PLUGIN --> VUECMD --> HANDOFF
```

## [tauri-vscode](https://github.com/tauri-apps/tauri-vscode)

This project enhances the VS Code interface with several nice-to-have features.

Same as the others in this section &mdash; a separate repository, touching this codebase only
at these points:

```mermaid
flowchart TD
  EXT["tauri-vscode extension<br/>separate repository, not vendored here"]
  SCHEMA["tauri.conf.json / capability files get<br/>JSON Schema validation + autocomplete<br/>from schema.tauri.app<br/>(tauri-schema-worker, see above)"]
  COMMANDS["Command palette:<br/>Tauri: Init, Tauri: Generate Icons, Tauri: Dev, ..."]
  SHELLOUT["Shells out to the tauri CLI<br/>(@tauri-apps/cli / tauri-cli, see diagrams above)"]
  RUST["rust-analyzer integration for<br/>src-tauri/ as an ordinary Cargo crate"]

  EXT --> SCHEMA
  EXT --> COMMANDS --> SHELLOUT
  EXT --> RUST
```

# Tauri Plugins [documentation](https://v2.tauri.app/develop/plugins/)

Generally speaking, plugins are authored by third parties (even though there may be official, supported plugins). A plugin generally does 3 things:

1. It provides rust code to do "something".
2. It provides interface glue to make it easy to integrate into an app.
3. It provides a JS API for interfacing with the rust code.

Here are several examples of Tauri Plugins:

- <https://github.com/tauri-apps/tauri-plugin-sql>
- <https://github.com/tauri-apps/tauri-plugin-stronghold>
- <https://github.com/tauri-apps/tauri-plugin-authenticator>

# Workflows

## What does the Development flow look like?

A developer must first install the prerequisite toolchains for creating a Tauri app. At the very least this will entail installing rust & cargo, and most likely also a modern version of node.js and potentially another package manager. Some platforms may also require other tooling and libraries, but this has been documented carefully in the respective platform docs.

Because of the many ways to build front-ends, we will stick with a common node.js based approach for development. (Note: Tauri does not by default ship a node.js runtime.)

The easiest way to do this is to run the following:

```
npm create tauri-app
```

Which will ask you a bunch of questions about the framework you want to install and then create everything you need in a single folder - some via the placement of template files and some through normal installation procedures of your framework.

> If you don't use this process, you will have to manually install the tauri cli, initialise tauri and manually configure the `tauri.conf.json` file.

Once everything is installed, you can run:

```
pnpm tauri dev
-or-
yarn tauri dev
-or-
npm run tauri dev
```

This will do several things:

1. start the JS Framework devserver
2. begin the long process of downloading and compiling the rust libraries
3. open an application window with devtools enabled
4. keep a long-lived console alive

If you change your HTML/CSS/TS/JS, your framework devserver should give you its best shot at instant hot module reloading and you will see the changes instantly.

If you modify your rust code or anything in the Cargo.toml, the window will close while rust recompiles. When finished it will reload.

If you need to get deeper insight into your current project, or triage requires investigation of installed components, just run:

```
pnpm tauri info
```

## What does the Release flow look like?

The release flow begins with proper configuration in the `tauri.conf.json` file. In this file, the developer can configure not only the basic behaviour of the application (like window size and decoration), they can also provide settings for signing and updating.

Depending upon the operating system that the developer (or CI) is building the application on, there will be an app built for them for that system. (Cross compilation is not currently available, however there is an official [GitHub Action](https://github.com/tauri-apps/tauri-action) that can be used to build for all platforms.)

To kick off this process, just:

```
pnpm tauri build
```

After some time, the process will end and you can see the results in the `./src-tauri/target/release` folder.

## What does the End-User flow look like?

End users will be provided with binaries in ways that are appropriate for their systems. Whether macOS, Linux, or Windows, direct download or store installations - they will be able to follow procedures for installing and removing that they are used to.

## What does the Updating flow look like?

When a new version is ready, the developer publishes the new signed artifacts to a server (that they have configured within `tauri.conf.json`).

The application can poll this server to see if there is a new release. When there is a new release, the user is prompted to update. The application update is downloaded, verified (checksum & signature), updated, closed, and restarted.

## License

Tauri itself is licensed under MIT or Apache-2.0. If you repackage it and modify any source code, it is your responsibility to verify that you are complying with all upstream licenses. Tauri is provided AS-IS with no explicit claim for suitability for any purpose.

Here you may peruse our [Software Bill of Materials](https://app.fossa.com/projects/git%2Bgithub.com%2Ftauri-apps%2Ftauri).
