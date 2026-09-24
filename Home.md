# Coffee Pub Magpie

**Audience:** anyone deciding whether to run Coffee Pub Magpie, or looking for where to read more
about it.

Self-hosted voice and video for the table. Each player signs in once with a login and password, or
with a personal link, allows camera and microphone, and is in. Nothing to install. Every player is
also available to OBS as a separate Browser Source: their camera, or a set of pictures the game
master assigns when the camera is off. It is built for recording Foundry VTT sessions alongside
Coffee Pub Studio, and it runs on your own server; nothing about your table is sent to anyone else.

Known defects and their workarounds are in [Known issues](known-issues).

## Running a table

- [Getting started](userguide-getting-started) -- running the server and signing in
  for the first time.
- [The table](userguide-table) -- joining a room, the controls, chat, reactions,
  away, and the pop-out window.
- [Accounts, roles and permissions](userguide-accounts) -- who can do what, guests,
  invites, and personal links.
- [Rooms](userguide-rooms) -- the Lobby, room settings, members, and stepping aside.
- [Participant and Character images](userguide-images) -- the pictures OBS shows for
  each player.
- [Magpie in OBS](userguide-obs) -- adding a player to OBS by hand.
- [Server settings](userguide-server-settings) -- every tab of the Manage page.
- [Your environment](userguide-environments) -- an owner's view on a hosted server: the plan, the caps, a copy, leaving.
- [Modules](userguide-modules) -- adding features with a module zip.
- [Calendar](userguide-calendar) -- events and reminders, for the server and for each room.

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
- [Room layout architecture](architecture-room-layout) -- the grid of modules, docked
  and floating bars, and the layout rules.

See the [repository README](https://github.com/Drowbe/coffee-pub-tavern) for requirements and the
short install summary.
