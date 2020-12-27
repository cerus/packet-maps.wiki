# Performance

`packet-maps` is pretty light on the server performance. There's one exception though: Matching RGB values with map colors.

When you match your RGB value the library will loop through every single map color (~250) and find the one that's closest to the color you provided. This is a heavy operation and it is advised to cache the results. Matching a few colors on the go is fine but matching a whole 256 * 256 image every tick will lag the server out **a lot**.

`packet-maps` has built in caching functionality. I will update this page in a few hours and go into more detail.