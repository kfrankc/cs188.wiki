In this project, we implemented a recursive path finding algorithm. We detail it below (found in `findpath.py`):

### find_path function

Our `find_path` function takes in a grayscale image, and will traverse from bottom-left corner to the right, using a double for loop:

```python
[rowMax, colMax] = img_gray.shape
for r in xrange(rowMax-2, 1, -1):
   for c in xrange(2, colMax-2, 1):
      # some code here...
```

Inside the loop, we will attempt to find the first instance of a white pixel. This will act as our start point for a single path. We will then call a `search` function, which is outlined as follows:

### search function

This recursive function has the following definition: `def search(search_list, img, r, c)`.

* `search_list` is the list (in-order) of `(row, col)` that pertain to one path. This will be accumulated in the recursion
* `img` is the numpy array that represents our grayscale image
* `r` is the current row value
* `c` is the current column value




