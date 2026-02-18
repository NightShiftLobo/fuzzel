# 🐺 NightShift Lobo - Fuzzel Themes

## Flavours

- `eclipse`
- `shadow`
- `obsidian`
- `dawn`

Each flavour includes these accent variants:

- `deep-indigo`
- `horizon-blue`
- `calm-lagoon`
- `muted-aqua`
- `olive-meadow`
- `soft-ochre`
- `clay-ember`
- `terracotta-rose`
- `morning-violet`
- `focus-blue`
- `warm-highlight`
- `storm-grey`

## Usage

Alright mate 😌 let’s make it original and Nightshift-Lobo-worthy:

---

### Applying Nightshift Lobo to Fuzzel

1. Open your `fuzzel.ini` configuration file.
   You’ll find it in:

   ```bash
   $XDG_CONFIG_HOME/fuzzel/
   ```

   If `$XDG_CONFIG_HOME` isn’t set, the location for home:

   ```bash
   $HOME/.config/fuzzel/fuzzel.ini
   ```

   else, in the default location

   ```bash
   /etc/xdg/fuzzel/fuzzel.ini
   ```

2. If your config already contains a `[colors]` section, delete it. Nightshift Lobo handles that separately.

3. Pick your preferred **Eclipse flavour + accent** combination from the `Eclipse/` directory.

4. If you’re running **Fuzzel ≥ 1.10**, add an `include=` line inside the `main` section of `fuzzel.ini`:

   ```ini
   include=/absolute/path/to/fuzzel/Eclipse/arctic-pulse.ini
   ```

   If you’re using **Fuzzel < 1.10**, simply copy the contents of your chosen theme file directly into `fuzzel.ini`.

5. Save the file and relaunch fuzzel — either through your keybinding or straight from the terminal.

Invoke fuzzel using a keybinding or from the terminal.
