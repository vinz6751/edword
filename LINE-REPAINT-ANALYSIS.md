# Why typing repaints the whole line, and how to paint just the new character

Branch: `investigate/line-repaint-granularity`

## The redraw path (Atari ST / GEM build)

```
text_key()                     gemwin.c:2316
  keep_lines(d)                snapshot d->lines into old_lines[]
  text_key2()                  the actual edit
    doc_type()                 insert the character
    after_typing(d, from)      gemwin.c:1709
      edited(d, from, 1)       gemwin.c:1684
        doc_layout(d)          re-wrap / re-flow
        refresh_changed(d)     gemwin.c:1671 — find changed lines
          refresh_changed1()   gemwin.c:1645
            same_line()        memcmp on LINE structs (start adjusted by shift)
            lines_span()       compute screen Y range of changed lines
            redraw_area()      gemwin.c:1216 — full pane-width rectangle
              draw_window()    gemwin.c:1154
                draw_text_pane()  gemwin.c:385
                  draw_page()     win/winrend.c:436
                    draw_line_ex()  win/winrend.c:267 — draws every char in the line
```

The same structure exists in the PC GEM build (`win/winwin.c:962` / `:1010`).

## Why the whole line is repainted

`refresh_changed1()` already narrows the redraw to the **changed lines only**
(by diffing the `LINE` array before and after `doc_layout`). But the rectangle
it passes to `redraw_area()` always spans the **full width of the text pane**:

```c
r.g_x = tp.g_x; r.g_w = tp.g_w;   /* gemwin.c:1668 */
```

Inside that rectangle, `draw_page()` calls `draw_line_ex()` for every visible
line, and `draw_line_ex()` draws **all characters** of the line. The VDI clip
rectangle is the only thing limiting what reaches the screen, and that clip is
the full pane width.

So the current granularity is **line-level**, not character-level. Typing one
character at the end of a line repaints every character on that line.

## Why it's not trivial to fix

1. **Mid-line insertion shifts everything after it.** If you type in the middle
   of a line, every character from the insertion point to the end of the line
   moves right. You can't just paint the new glyph — you must repaint from the
   insertion x to the line's right edge (or to the pane edge).

2. **The redraw rectangle is axis-aligned and full-width.** `redraw_area()` takes
   a `GRECT` and passes it to `draw_window()`, which redraws everything inside
   it. There is no "draw only cells [a,b) of line li" entry point.

3. **`draw_line_ex()` has no sub-range parameter.** It always iterates from
   `ln->start` to `ln->start + ln->len`.

## Improvement suggestions

### 1. Narrow the redraw rectangle horizontally (simplest, biggest win)

When `refresh_changed1()` identifies the changed line(s), also compute the
**x-range of the changed cells** within that line. For a single-character
insertion at document position `from`:

- Find the line `li = doc_find_line(d, from)`.
- Find the x position of `from` within the line: `x0 = doc_x_of(d, li, from)`.
- The redraw rectangle becomes:
  - `r.g_x = scr_x(d, &tp, ln->x + x0) - 1`
  - `r.g_w = tp.g_x + tp.g_w - r.g_x`  (to the right edge of the pane)
  - `r.g_y` / `r.g_h` as today (the line's vertical span).

This works because `draw_line_ex()` draws the whole line, but the VDI clip
limits output to the rectangle — so only the portion from `x0` onward is
actually painted. No changes needed in the drawing code itself.

For **append at end of line** (the most common case), `x0` is the x of the last
character, so the rectangle is just wide enough for the new character.

### 2. Add a sub-line redraw helper

Add a function like:

```c
static void refresh_range(DOC *d, long from, long to);
```

that computes the screen rectangle covering cells `[from, to)` across their
line(s) and calls `redraw_area()` with it. `edited()` can call this instead of
`refresh_changed()` when the edit is a simple insertion/deletion that doesn't
change line count.

### 3. Pass a cell range to draw_line_ex (optional, for very narrow redraws)

For the common "typed one char at end of line" case, add optional `long k0,
long k1` parameters to `draw_line_ex()` so it only iterates cells in
`[k0, k1)`. Combined with a tight clip rectangle this avoids even iterating
the unchanged cells. Lower priority — the VDI clip in suggestion 1 already
prevents the actual pixel writes.

### Recommended approach

Implement suggestion 1 first: in `refresh_changed1()` (both `gemwin.c` and
`win/winwin.c`), after finding the changed line range `[a, en]`, also find the
leftmost changed x within the first changed line using `doc_x_of()`. Set
`r.g_x` and `r.g_w` accordingly instead of using the full pane width. This is a
small, contained change that turns line-level repaints into partial-line
repaints for the common typing case.
