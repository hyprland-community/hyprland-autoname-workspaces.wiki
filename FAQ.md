## How to style workspaces with html tags and keep the natural sorting order in waybar?

Suppose you want to use `format.workspace` config to make the workspace numbers red. One potential configuration would look like so:

```toml
[format]
workspace = "<span color='red'>{id}:</span>{delim}{clients}"
```

However what you'll discover is that natural sorting order is no longer applied, e.g. workspace `10` will be before workspace `1`, like so:

![image](https://github.com/hyprland-community/hyprland-autoname-workspaces/assets/1177900/ba23c619-f8f8-45e5-b617-2783851a6b1a)

This happens because waybar seems to be parsing numbers as the very first characters in the workspace names, and if it finds numbers, then it sorts the workspaces as numbers (10 > 1 in "10:" and "1:") as opposed to characters ('1' == '1', '0' < ':' in "10:" and "1:").

In other words, if you want to preserve natural sorting order of the workspaces, you **must** have `{id}` as the very first item in your `format.workspace` config.

The goal of having red numbers is achievable by setting the color of numbers in waybar's `style.css`:

```css
#workspaces button {
  color: red;
}
```

And then in `format.workspace` color *everything else* instead, e.g. like so:

```toml
[format]
workspace = "{id}:<span color='white'>{delim}{clients}</span>"
```

The result is the expected behavior:

![image](https://github.com/hyprland-community/hyprland-autoname-workspaces/assets/1177900/0cfac543-30a5-4c46-b0d8-b07ba68d51a1)
