I was curious if `shift` had an impact on `$@`. Namely, when `shift` is called, is the popped value removed from the value of `$@`?

It turns out it is.

This comes in handy when building a tool with multiple commands.

## The Experiment

Here's a quick script to generate a demonstration script:

```sh
cat <<"EOF" > shifty.sh
while (( "$#" )); do
  echo '$@: ' $@
  echo '$1: ' $1
  echo
  shift
done
EOF
```

Make it runnable:

```sh
chmod +x shifty.sh
```

Invoke it with a series of arguments:

```sh
bash shifty.sh the quick brown fox
```

And here's the result show in the value in `$@` and `$1`:

```
$@:  the quick brown fox
$1:  the

$@:  quick brown fox
$1:  quick

$@:  brown fox
$1:  brown

$@:  fox
$1:  fox
```