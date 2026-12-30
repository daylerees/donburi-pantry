# Reviewing

The check on each pull request fetches the rice and describes it. It runs nothing from it. A green
check means that a computer found nothing wrong. It does not mean that the rice is safe.

Read the report under the check's **Summary**, and then:

1. **Files.** A pull request for a rice changes only `rices/<author>/<package>.toml`. Be careful
   with one that changes anything else, above all `.github`, which can change the check itself.
2. **Who.** The person who offers it must control the repository. If the report asks you to check
   that, ask them to do something only its owner could, such as adding a word to its README.
3. **What runs.** Open the repository at exactly the commit in the entry, and read each script and
   startup line in the report. Do not list what you do not understand. Stop at anything that
   downloads and runs something, hides what it does, reads keys, browsers or wallets, uses `sudo`,
   or changes files outside its own.
4. **Programs in the package.** Ask for the source instead of accepting something compiled.
5. **Pictures and credit.** Look at the pictures. Ask where wallpapers, fonts and icons came from if
   `assets` does not say.

For a new version, the report shows only what is new or changed among the things that run. It gets
the same care: it runs on the computers of everybody who updates.

## Taking one out

Move its file from `rices` to `removed`, and replace its contents:

```toml
reason = "What happened, and what people who have it should do."
harmful = true   # only if they should stop using it: Donburi then warns them
```

Donburi looks for this once a day, when its window is opened.
