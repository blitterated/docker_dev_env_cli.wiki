Why doesn't `docker exec` with quotes on the command line work the same in a script?


A working example from the command line

```
λ (master #) ~/src/docker-dev-env-cli: docker exec ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a bash -c 'export PATH=/command:${PATH}; env'
HOSTNAME=ec2832e8d244
PWD=/root
HOME=/root
SHLVL=1
PATH=/command:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
_=/usr/bin/env
```

```
docker events:
2022-03-10T14:58:44.112109700-06:00 container exec_create: bash -c export PATH=/command:${PATH}; env ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a (execID=190378aaf466703d0ecca7d06f592e078567796fe66551d9effb9ca093531f80, image=dde, name=nervous_leavitt)
2022-03-10T14:58:44.127879400-06:00 container exec_start: bash -c export PATH=/command:${PATH}; env ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a (execID=190378aaf466703d0ecca7d06f592e078567796fe66551d9effb9ca093531f80, image=dde, name=nervous_leavitt)
2022-03-10T14:58:44.188935200-06:00 container exec_die ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a (execID=190378aaf466703d0ecca7d06f592e078567796fe66551d9effb9ca093531f80, exitCode=0, image=dde, name=nervous_leavitt)
```





A failed example from inside a script using the same single quotes in the above example.

```
λ (master #) ~/src/docker-dev-env-cli: ./dde exec env
EXEC_CMD: bash -c 'export PATH=/command:${PATH}; env'
PATH=/command:${PATH};: -c: line 0: unexpected EOF while looking for matching `''
PATH=/command:${PATH};: -c: line 1: syntax error: unexpected end of file
```

```
docker events:
2022-03-10T14:57:37.739726700-06:00 container exec_create: bash -c 'export PATH=/command:${PATH}; env' ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a (execID=8523207ab15c5f985b545dd7284aeedb124203439f46c6efcd6a111395e904b0, image=dde, name=nervous_leavitt)
2022-03-10T14:57:37.754013500-06:00 container exec_start: bash -c 'export PATH=/command:${PATH}; env' ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a (execID=8523207ab15c5f985b545dd7284aeedb124203439f46c6efcd6a111395e904b0, image=dde, name=nervous_leavitt)
2022-03-10T14:57:37.813063000-06:00 container exec_die ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a (execID=8523207ab15c5f985b545dd7284aeedb124203439f46c6efcd6a111395e904b0, exitCode=1, image=dde, name=nervous_leavitt)
```


------------


A failed example from inside a script without using ingle quotes and escaping the "$" in "${PATH}".

```
λ (master #) ~/src/docker-dev-env-cli: ./dde exec env
EXEC_CMD: bash -c export PATH=/command:\${PATH}; env
declare -x HOME="/root"
declare -x HOSTNAME="ec2832e8d244"
declare -x OLDPWD
declare -x PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
declare -x PWD="/root"
declare -x SHLVL="1"
declare -x TERM="xterm"
```

```
docker events:
2022-03-10T15:04:23.955484400-06:00 container exec_create: bash -c export PATH=/command:\${PATH}; env ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a (execID=dbfb7e33619038308c36601ca8102299d2f06c4a95107f08af0976904d49f3e3, image=dde, name=nervous_leavitt)
2022-03-10T15:04:23.969984300-06:00 container exec_start: bash -c export PATH=/command:\${PATH}; env ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a (execID=dbfb7e33619038308c36601ca8102299d2f06c4a95107f08af0976904d49f3e3, image=dde, name=nervous_leavitt)
2022-03-10T15:04:24.024787200-06:00 container exec_die ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a (execID=dbfb7e33619038308c36601ca8102299d2f06c4a95107f08af0976904d49f3e3, exitCode=0, image=dde, name=nervous_leavitt)
```


------------


A failed example from inside a script without using ingle quotes or escaping the "$" in "${PATH}".

```
λ (master #) ~/src/docker-dev-env-cli: ./dde exec env
EXEC_CMD: bash -c export PATH=/command:${PATH}; env
declare -x HOME="/root"
declare -x HOSTNAME="ec2832e8d244"
declare -x OLDPWD
declare -x PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
declare -x PWD="/root"
declare -x SHLVL="1"
declare -x TERM="xterm"
```

```
docker events:
2022-03-10T15:06:51.155668400-06:00 container exec_create: bash -c export PATH=/command:${PATH}; env ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a (execID=82a0baf0873f574ef59eda15b49ffa301d745ba0b015dfbab971f27e5e2f776d, image=dde, name=nervous_leavitt)
2022-03-10T15:06:51.171601600-06:00 container exec_start: bash -c export PATH=/command:${PATH}; env ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a (execID=82a0baf0873f574ef59eda15b49ffa301d745ba0b015dfbab971f27e5e2f776d, image=dde, name=nervous_leavitt)
2022-03-10T15:06:51.234342500-06:00 container exec_die ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a (execID=82a0baf0873f574ef59eda15b49ffa301d745ba0b015dfbab971f27e5e2f776d, exitCode=0, image=dde, name=nervous_leavitt)
```

WTF, here's the working and above non-working. They both logged the same command string to Docker Events

```
2022-03-10T14:58:44.112109700-06:00 container exec_create: bash -c export PATH=/command:${PATH}; env ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a (execID=190378aaf466703d0ecca7d06f592e078567796fe66551d9effb9ca093531f80, image=dde, name=nervous_leavitt)
2022-03-10T15:06:51.155668400-06:00 container exec_create: bash -c export PATH=/command:${PATH}; env ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a (execID=82a0baf0873f574ef59eda15b49ffa301d745ba0b015dfbab971f27e5e2f776d, image=dde, name=nervous_leavitt)
```


------------------------------------------------------------



Let's try with `curl`

...and I see the problem. Multiple bash shells needing their own double and single quotes, but bash can't escape single quotes. Plus the JSON also needs its own double and single quotes. 


Here's the JSON payload we need to create an exec instance with the command we want to run.

```json
{"AttachStdin": false, "AttachStdout": true, "AttachStderr": true, "DetachKeys": "ctrl-p,ctrl-q", "Tty": false, "Cmd": [ "bash", "-c",  "'export PATH=/command:${PATH}; env'" ]}
```

Here's the curl statement to create the exec instance.
`-i` (print response) and `-L` (follow redirect) were helpful for trouble shooting requests.

This one didn't work. `${PATH}` got interpolated in the local shell.

```sh
#curl -i -XPOST --unix-socket /var/run/docker.sock -d "{\"AttachStdin\": false, \"AttachStdout\": true, \"AttachStderr\": true, \"DetachKeys\": \"ctrl-p,ctrl-q\", \"Tty\": false, \"Cmd\": [ \"bash\", \"-c\",  \"'export PATH=/command:${PATH}; env'\" ]}" -H "Content-Type: application/json" "http://localhost/containers/ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a/exec"
```

This one worked fine

```sh
curl -i -XPOST --unix-socket /var/run/docker.sock -d '{"AttachStdin": false, "AttachStdout": true, "AttachStderr": true, "DetachKeys": "ctrl-p,ctrl-q", "Tty": false, "Cmd": [ "bash", "-c",  "export PATH=/command:${PATH}; env" ]}' -H "Content-Type: application/json" "http://localhost/containers/ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a/exec"
```

Here's the output

```
Api-Version: 1.41
Content-Type: application/json
Date: Fri, 11 Mar 2022 18:32:57 GMT
Docker-Experimental: true
Ostype: linux
Server: Docker/20.10.12 (linux)
Transfer-Encoding: chunked

{"Id":"0f8f4961f0700d344d203760fb6a42711006dc6c2e0813c524c3a2a6783a76c2"}
```

Use the Id in the response above to start a new exec instance.

Here's the JSON payload we need to start an exec instance.

```json
{"Detach": false, "Tty": false}
```

Here's the curl statement to start the exec instance.

```sh
curl -i -XPOST --output - --unix-socket /var/run/docker.sock -d '{"Detach": false, "Tty": false}' -H "Content-Type: application/json" "http://localhost/exec/0f8f4961f0700d344d203760fb6a42711006dc6c2e0813c524c3a2a6783a76c2/start"
```

Inspect an exec instance

```sh
curl -XGET --unix-socket /var/run/docker.sock "http://localhost/exec/0f8f4961f0700d344d203760fb6a42711006dc6c2e0813c524c3a2a6783a76c2/json" | jq
```

