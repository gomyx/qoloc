# qoloc examples

Worked examples for qoloc: each one shows a small input with a dmarc sort problem and the exact report it produces.

## Example 1

```
$ qoloc sample1.txt
qoloc: record 1: ok (dmarc sort)
```

Exit status: 0.

## Example 2

```
$ qoloc sample2.txt
qoloc: record 2: fix (dmarc sort)
```

Exit status: 1.

## Example 3

```
$ qoloc sample3.txt
qoloc: record 3: fix (dmarc sort)
```

Exit status: 1.

