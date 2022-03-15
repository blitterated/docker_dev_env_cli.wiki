
A quick little experiment to check on behavior since bash's syntax is so esoteric.

A script to create the script:

```sh
cat <<"EOF" > iffy.sh
#!/usr/bin/env bash

check_it() {
  if [[ ! -f $1 ]]; then
    return 1;
  fi
}

if check_it $1; then
  echo $?: file exists;
else
  echo $?: no file;
fi
EOF
```