# Game Styles

The Potatix Engine supports loading different game styles. There are built-in styles as well as custom styles.

## Built-in Styles

The following built-in styles are available:

* `None` - No style, objective play
* `attacker` - Direct attacks, activity
* `defender` - King safety, stability, defense
* `positional_player` - Pawn structure, good piece positioning
* `dynamic_player` - Activity, mobility, dynamic imbalances
* `solid_player` - Safe, structured, risk-averse play
* `endgame_oriented` - Focuses on the endgame and long-term positional advantages
* `counter_attacker` - Attacks through counterplay, exploiting the opponent's mistakes

> Note that it has not been tested how much each style actually changes the engine's moves.

## Custom Styles

The Potatix Engine looks for custom styles in the `custom_styles.json` file. Custom game styles must be defined according to the format described in the [example file](https://github.com/Balx13/Potatix_Engine/blob/main/custom_styles.json).

The engine automatically adds the `Custom_` prefix to the names of custom styles.

## Configuring Styles

### Listing Available Styles

When the `uci` command is entered, all available options will be displayed:

```
id name Potatix Engine
id author Balazs Andre
option name MultiPV type spin default 1 min 1 max 64
option name MaxDepth type spin default 100 min 1 max 100000
option name TTSize type spin default 1000000 min 1 max 100000000
option name GameStyle type combo default None var Attacker var Defender var Positional_player var Dynamic_player var Solid_player var Endgame_oriented var Counter_attacker var None
uciok
```

The second-to-last line, `option name GameStyle`, specifies which game styles are available. The default style is `None`.

In the example above, the available styles are: `None`, `Attacker`, `Defender`, `Positional_Player`, `Dynamic_player`, `Solid_player`, `Endgame_oriented`, and `Counter_attacker`.

### Setting a Style

The selected game style can be set using the following command:

`setoption name GameStyle value <style>`

where `<style>` is the selected game style.

Example:

`setoption name GameStyle value Attacker`