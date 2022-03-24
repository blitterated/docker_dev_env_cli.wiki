## The \$@ Experiment

I was curious if `shift` had an impact on `$@`. Namely, when `shift` is called, is the popped value removed from the value of `$@`?

It turns out it is.

This comes in handy when building a tool with multiple commands.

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

And here's the result showing the value in `$@` and `$1`:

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

## The missing argument experiment

Next, I wanted to see the behavior when there was nothing to shift.

Here's a little wrapper function around `shift` so we can look at the return code based on whether or not an argument is passed in.

```sh
shift_it() {
  shift
  return $?
}
```

And now let's try it out. Here's a call with an argument.

```sh
shift_it an_argument
echo return code: $?
```

The result is a zero, which means no error.

```
return code: 0
```

Here's a call with no argument.

```sh
shift_it
echo return code: $?
```

The result is a one, which indicates an error.

```
return code: 1
```
