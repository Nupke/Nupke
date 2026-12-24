# Why cards disappeared when I scrolled back up

*Andrey Girin · React performance*

Flick down a long column of cards, stop, then scroll up a little to find the card you just passed. For a moment, part of the column goes blank. Then the cards pop back into place.

I wanted to separate two problems that look identical on screen. Was the client waiting for data, or had it removed a card from the DOM too early? I could test the second possibility with the entire list in memory.

## What the first fix missed

I was working on a virtualized board. Each column mounted only the cards in view and a few more on either side. That extra space is called *overscan*.

For fast downward scrolling, I’d made the buffer below the viewport grow with scroll speed. I also started fetching the next page earlier. Both changes helped when I kept going in the same direction.

Then I tried stopping and scrolling back up. The estimate of how fast I was moving had already fallen to zero. The rows I’d just read could have been unmounted by then. By the time a new scroll event told the list to prepare for upward movement, I was already looking at the space those cards should occupy.

## Keep the previous screen ready

Here’s a small example with four visible cards. I’ve stopped at cards 15–18. If I move up three rows, I need cards 12–15 immediately.

![With one extra row above the viewport, cards 12 and 13 need to mount again. Keeping four rows above makes all of cards 12–15 available.](../assets/reversal.svg)

I kept a bounded strip of cards mounted above the viewport even when the board was idle. Below it, I kept the speed-based buffer. The list library could also render extra rows in batches, so I counted those rows against the same budget. Otherwise, the two settings would silently add up.

There’s a cost. Every column now keeps a little more of the page alive at rest. On a board with many columns, even a few extra cards per column add up. I wanted a test that would catch both an empty buffer and one that grew without limit.

## Test the trip back

I used a fixed row height and a list long enough for virtualization to kick in. The useful part of the test was saving a reference to a card before scrolling past it.

1. Scroll to a card and keep its DOM node.
2. Move down far enough to push it offscreen, but keep it within the buffer. Check that the **same node** is still mounted.
3. Check that a card much farther up has left the DOM.
4. Record the card render count, move up one row and check that the count hasn’t changed.

A test that only looked for the card’s title at the end would pass even if React had removed the card and built it again. Comparing the node catches that difference.

There’s one thing that test can’t tell me. Did the browser paint a blank frame? For that, I’d record a performance trace with screenshots and repeat the same gesture. **Scroll fast, pause, then go back a little.** Skipping the pause can hide the bug because the list still thinks you’re moving.

[Back to my profile](https://github.com/Nupke)
