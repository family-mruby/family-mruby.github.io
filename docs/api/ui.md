# UI Widgets (`FmrbUI`)

A set of widgets for apps that draw their own window. It draws buttons and other controls,
tests clicks against them and shows the pressed state.

```ruby
def on_create
  @ui = FmrbUI.new(self)
  @ui.label(:title, 0, 0, 108, 10, "Motif")
  @ui.toggle(:round, 0, 12, 50, 16, "Round", group: :motif, on: true)
  @ui.toggle(:diamond, 58, 12, 50, 16, "Diamond", group: :motif)
  @ui.button(:save, 0, 34, 108, 14, "Save")
  @ui.flush
end

def on_event(ev)
  case @ui.handle(ev)
  when :round, :diamond then redraw
  when :save then save
  end
  @ui.flush
end
```

<div align="center">
  <img src="/images/widgets_kamon.png" width="620" alt="The Kamon app: a drawing on the left, and a panel of toggles and steppers on the right">
  <br><em>The Kamon demo's panel: labels, two groups of toggles, and steppers with a unit</em>
</div>

## Design

Widgets are made in `on_create`. The event and redraw paths allocate no memory.

Nothing is drawn per frame. Each widget carries a dirty flag, and `flush` draws the changed
widgets and calls `present` once. When nothing changed it draws nothing.

## Creating a `FmrbUI`

`FmrbUI.new(app, bg: …, text_size: 1, bg_painter: nil)`

Pass the app itself. The canvas is read from it, and widget coordinates are those of `@gfx`:
(0, 0) is the top-left of the user area, and moves with it on a resize or fullscreen.

| Argument | |
|---|---|
| `bg:` | The colour a widget paints inside itself — a Label's box, a Stepper's value field, a Scrollbar's track. Defaults to the window background |
| `text_size:` | The default scale for the widgets made from here on. A widget can override it with its own `text_size:` |
| `bg_painter:` | The object that repaints the background where a widget used to be |

Without it, the area of a hidden widget is filled with `bg:`. Where the background is not one
colour — a wallpaper, a border, a rounded corner — pass an object with a
`paint_bg_rect(gfx, x, y, w, h)` method, usually `self`:

```ruby
@ui = FmrbUI.new(self, bg_painter: self)

def paint_bg_rect(gfx, x, y, w, h)
  gfx.fill_rect(x, y, w, h, 0x01)
end
```

`paint_bg_rect` should only draw the background: do not call `present` or allocate memory in it, and
restore any text size or font it changes. The method name is fixed.

## The widgets

| Factory | |
|---|---|
| `label(id, x, y, w, h, text, align: :left, text_size: nil, color: nil)` | Text. `align:` is `:left` / `:center` / `:right`. `color:` is the text's colour **(since 3.5.2)** |
| `button(id, x, y, w, h, text, accent: nil)` | A push button. Inverted while held; `handle` reports the id when it is released on top of it |
| `toggle(id, x, y, w, h, text, group: nil, on: false, on_text: nil)` | On/off. Toggles sharing a `group:` behave as radio buttons |
| `stepper(id, x, y, w, h, value, min, max, step = 1)` | A `< value >` control. Stops at `min` / `max` |
| `enum(id, x, y, w, h, options, index: 0)` | A `< choice >` control over an array of strings. Builds no string when moved, so it is lighter than a Stepper |
| `scrollbar(id, x, y, w, h, total, visible, scroll = 0)` | A scrollbar |
| `text_field(id, x, y, w, h, text = "", max: 32)` | One line of text input |
| `tabs(id, x, y, w, h, labels, selected: 0)` | Tabs. `handle` returns the id only when the choice changes, and `value(id)` is its index **(since 3.7.0)** |

`accent:` paints a button in a given RGB332 colour instead of the theme's. Use it for
controls whose colour carries meaning — a confirm dialog's Yes, a transport's Stop.
On a Toggle it is the on colour.

A Stepper can be given a unit right after it is made: `@size.suffix = "%"` shows `70%`.

A text field takes the focus on a click, and keys go to whichever field has it. `Enter`
makes `handle` report the id, `Escape` drops the focus. The caret does not blink — blinking
would mean drawing every frame — and there are no arrow keys: characters go on the end and
backspace takes from the end.

Japanese can be typed too **(since 3.3.0)**. `max` counts half-width characters; a full-width one counts as two.

## Driving it

| Method | |
|---|---|
| `handle(ev)` | Feed one event. Returns the id of the widget whose operation completed, or `nil`. A press only updates the pressed look; the id comes on release over the same widget |
| `flush` | Draw the changed widgets. `true` when anything was drawn (and `present` was called once), `false` when nothing changed |

Call `flush` after drawing your own picture, so `present` happens once.

## Changing a widget from the app

| Method | |
|---|---|
| `set_text(id, text)` | Change the text |
| `set_on(id, on)` / `on?(id)` | A toggle's state |
| `set_value(id, value)` / `value(id)` | A stepper's or enum's value |
| `set_range(id, min, max)` | A stepper's limits |
| `option_text(id)` | The chosen string of an enum |
| `field_text(id)` / `set_field_text(id, text)` | A text field's contents |
| `set_enabled(id, flag)` | Enable or grey out |
| `set_visible(id, flag)` | Show or hide. Hide before the flush that is meant to take it off screen |
| `move(id, x, y, w, h)` | Move and resize |
| `focus(id)` | Give a widget the focus |
| `invalidate_all` | Mark every widget for redraw |

## Notes

1. Widgets are not drawn from `on_update`. They are drawn when `flush` is called
2. Widgets take no callbacks. Dispatch on the id `handle` returns
3. Coordinates are relative to the user area. A widget placed outside the window is reported
   when it is created
4. To take a widget off the screen, call `set_visible(id, false)` before `flush`
5. `bg:` is the colour a widget paints inside itself, not the colour of what is behind it
6. If you pass a `bg_painter`, `paint_bg_rect` should draw only the given rectangle

To clear the user area, use [`clear_user_area`](fmrb_app.md#window-operations). It
redraws the window frame and marks the widgets for redrawing.

## Click targets for a screen drawn whole (`FmrbUI::HitAreas`)

For a game or any app that redraws the whole screen each time, `FmrbUI::HitAreas` tells what
was clicked. It keeps a list of click targets and draws nothing; draw the buttons with
[`FmrbGfx#draw_button`](fmrb_gfx.md#fitting-text-into-a-width). Do not use it together with
the widgets above.

```ruby
@hits = FmrbUI::HitAreas.new

# while drawing
@hits.clear
@gfx.draw_button(x, y, 60, 16, "OK", theme_accent, theme_fg_light)
@hits.add(:ok, x, y, 60, 16)

# in on_event
case @hits.id_at(ev[:x], ev[:y])
when :ok then close_dialog
end
```

| Method | |
|---|---|
| `clear` | Empty the list, before drawing |
| `add(id, x, y, w, h [, data])` | Add a target. It lasts until the next `clear` |
| `at(x, y)` | `[id, x, y, w, h, data]` of the target at the point, or `nil`. Where targets overlap, the one added first wins |
| `id_at(x, y)` | The id of the target at the point, or `nil` |

## Related

- [FmrbApp](fmrb_app.md) — the base class of the app that uses the widgets
- [Colours](../file_formats/colors.md) — where a widget's colours come from
- [Drawing](fmrb_gfx.md)

<!-- BEGIN class reference links (generated by fmruby-core tools/ti/gen_site.rb; do not edit) -->
**Class reference:** [`FmrbUI`](reference/FmrbUI.md), [`FmrbUI::Widget`](reference/FmrbUI__Widget.md), [`FmrbUI::HitAreas`](reference/FmrbUI__HitAreas.md)
<!-- END class reference links -->
