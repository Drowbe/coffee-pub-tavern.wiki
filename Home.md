# Coffee Pub Magpie

**Audience:** anyone deciding whether to run Coffee Pub Magpie, or looking for where to read more
about it.

Self-hosted voice and video for a tabletop game. Each player signs in once with a login and password, or
with a personal link, allows camera and microphone, and is in. Nothing to install. Every player is
also available to OBS as a separate Browser Source: their camera, or a set of pictures the game
master assigns when the camera is off. It is built for recording Foundry VTT sessions alongside
Coffee Pub Studio, and it runs on your own server; nothing about your calls is sent to anyone else.

Known defects and their workarounds are in [Known issues](known-issues).

## Running Magpie

- [Getting started](userguide-getting-started) -- running the server and signing in
  for the first time.
- [The call](userguide-call) -- joining a space, the controls, chat, reactions,
  away, and the pop-out window.
- [Accounts, roles and permissions](userguide-accounts) -- who can do what, guests,
  invites, and personal links.
- [Spaces](userguide-spaces) -- the Lobby, a space's settings, members, and stepping aside.
- [Participant and Character images](userguide-images) -- the pictures OBS shows for
  each player.
- [Magpie in OBS](userguide-obs) -- adding a player to OBS by hand.
- [Manage](userguide-environment-settings) -- every tab of the Manage page, where an environment is set up.
- [Creating themes](userguide-themes) -- the colours, light and dark, and sharing a theme as a file.
- [Your environment](userguide-environments) -- an owner's view on a hosted server: the plan, the caps, a copy, leaving.
- [Templates](userguide-templates) -- setting an environment up for one use when it is made, such as Travel.
- [Modules](userguide-modules) -- adding features with a module zip.
- [Calendar](userguide-calendar) -- events and reminders, for the environment and for each space.

## For developers

- [OBS view links](api-obs-view) -- the URL contract for a player's OBS page.
- [Module SDK](api-module-sdk) -- writing a module: the manifest, the SDK, and the sandbox.
- [Modules API](api-modules) -- the routes for installing, managing and running modules.
- [Theme and design tokens](design-theme) -- the colors every page, and every
  module, must draw from.
- [Architecture overview](architecture-overview) -- the pieces, the technology,
  and where the code lives.
- [Modules architecture](architecture-modules) -- how module install and storage
  are built.
- [Canvas architecture](architecture-canvas) -- the canvas: its grid of modules, docked
  and floating, and the layout rules.
- [Module window architecture](architecture-module-window) -- the titlebar, toolbar and
  action bar the host draws around every module.
- [Navigation architecture](architecture-navigation) -- the header's two bars and the nav
  registry.
- [Environments architecture](architecture-environments) -- one host, many environments:
  the seam, the host console, the roles and the Names migration.

See the [repository README](https://github.com/Drowbe/coffee-pub-tavern) for requirements and the
short install summary.
