# mexew examples

Worked examples for mexew: each one shows a small input with a mtime guard problem and the exact report it produces.

## Example 1

```
$ mexew sample1.txt
mexew: entry 1: warn (mtime guard)
```

Exit status: 1.

## Example 2

```
$ mexew sample2.txt
mexew: entry 2: ok (mtime guard)
```

Exit status: 0.

## Example 3

```
$ mexew sample3.txt
mexew: entry 3: fix (mtime guard)
```

Exit status: 1.

