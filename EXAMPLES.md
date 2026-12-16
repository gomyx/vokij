# vokij examples

Worked examples for vokij: each one shows a small input with a healthcheck form problem and the exact report it produces.

## Example 1

```
$ vokij sample1.txt
vokij: instruction 1: fix (healthcheck form)
```

Exit status: 1.

## Example 2

```
$ vokij sample2.txt
vokij: instruction 2: ok (healthcheck form)
```

Exit status: 0.

## Example 3

```
$ vokij sample3.txt
vokij: instruction 3: warn (healthcheck form)
```

Exit status: 1.

