# Donburi pantry

A list of rices: complete Linux desktop environments for [Donburi](https://github.com/daylerees/donburi). They are free,
and they stay in their authors' own repositories. Here is only where to find them.

```sh
donburi search green dark
donburi import sam/quiet-forest
```

Listed does not mean safe. Somebody looked at each version before it was listed, but a rice is a
set of programs, and once you use it, it can do anything you can.

## Add yours

1. Make it a package: `donburi create`, or see `donburi docs`. Give it a licence and a picture.
2. Put it in a public git repository of your own: `donburi export <name> --folder <folder>`, then
   commit and push.
3. In that folder, run `donburi publish`. It checks everything, and prints an entry.
4. Open a pull request here with that entry, in `rices/<author>/<package>.toml`.

For a new version, do the last three steps again. Nobody gets it until the entry changes.

- Only list work from a repository that you control. `<author>` is your account name there.
- Plain dotfiles without a `donburi.toml` cannot be listed. Anybody can still import them by address.
- Credit what others made, with `based-on` and `assets` in `donburi.toml`.
- The first to list a name keeps it.

## Report a problem

Open an issue. For something that could hurt people who have a rice, use "Report a vulnerability"
under Security instead, so that it can be taken out first.

## Licence

The files here are under the [MIT licence](LICENSE). Each rice has its own, which `donburi search`
shows.
