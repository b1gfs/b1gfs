<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="b1gfs, systems and multiplayer engineering" src="assets/banner-light.svg" width="100%">
</picture>

I build the parts of games and their servers that players never see: the native code underneath, the network
between them, the runtimes that script them, and the tooling that ships and runs it all. Most of it is Rust and
C++, with Lua on top.

## What I work on

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Graphics and low level</h4>
      Direct3D 12 and translating between graphics APIs. x64 hooking and patching, DLL loaders, binary analysis,
      crash dumps and frame-time profiling.
    </td>
    <td width="50%" valign="top">
      <h4>Multiplayer and networking</h4>
      UDP protocols with versioned handshakes, state sync and interpolation, authoritative dedicated servers,
      culling, separate worlds on one server, and headless bots to test it under load.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h4>Scripting runtimes</h4>
      Lua and Luau embedded in Rust: plugin and mod systems with manifests, events, exports and permissions,
      and in-game UI written in HTML.
    </td>
    <td valign="top">
      <h4>Desktop apps</h4>
      Launchers in Rust and TypeScript on Tauri, auto-updaters with signed releases, installers and packaging.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h4>Web and infrastructure</h4>
      Serverless functions, static sites, object storage and tunnels. Public server lists, admin panels with
      their own auth, Linux servers and deploys.
    </td>
    <td valign="top">
      <h4>Integrations and data</h4>
      Discord bots, OAuth2 account linking, role-based access, webhooks and rate limits. SQLite, save systems
      and key-value stores.
    </td>
  </tr>
</table>

## Stack

<img alt="Rust, C++, Lua, TypeScript, JavaScript, Python, HTML, CSS, Tauri, SQLite, Linux, Discord, Git, GitHub Actions, PowerShell, VS Code" src="https://skillicons.dev/icons?i=rust,cpp,lua,ts,js,py,html,css,tauri,sqlite,linux,discord,git,githubactions,powershell,vscode&perline=8">

## How I work

- Tests first where it counts: end-to-end runs against real services and stand-ins, bots instead of guesses.
- Small, reviewable pull requests that say what was tested and what was not.
- Old clients keep working: features behind handshakes, settings with sane defaults.

## Now

Contributing fixes to open-source multiplayer projects.
