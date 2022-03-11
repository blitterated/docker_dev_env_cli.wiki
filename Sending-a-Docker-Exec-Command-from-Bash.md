# Why doesn't docker exec work the same in a script as it does on the command line when using quotes?

I've run into an issue where a doubly and singley quoted `bash -c` command will run fine with `docker exec` on the command line. But when run inside a script, the gaping maw of Bash Quotes Hell swallows me whole.

I felt a need to see what was being sent to `dockerd` in its rawest possible form. I discovered `docker events` while researching this. The experiments below require two terminal sessions.

1. One session running `docker events` to log out requests sent to the `dockerd` unix socket.
2. Another session for running the commands below and examing output.

Many of the experiments are based on an early version of the `dde` command in this repository. Each attempt slightly altered how the command for `docker exec` was being generated. 

Also, there was an `echo` statement to dump out the command string being passed to `docker exec`. Those lines start with `EXEC_CMD: `.

## A working example from the command line

```sh
docker exec ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a bash -c 'export PATH=/command:${PATH}; env'
```

Here's the output.

```
HOSTNAME=ec2832e8d244
PWD=/root
HOME=/root
SHLVL=1
PATH=/command:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
_=/usr/bin/env
```

Here's the events as reported by `docker events`

```
2022-03-10T14:58:44.112109700-06:00 container exec_create: bash -c export PATH=/command:${PATH}; env ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a (execID=190378aaf466703d0ecca7d06f592e078567796fe66551d9effb9ca093531f80, image=dde, name=nervous_leavitt)
2022-03-10T14:58:44.127879400-06:00 container exec_start: bash -c export PATH=/command:${PATH}; env ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a (execID=190378aaf466703d0ecca7d06f592e078567796fe66551d9effb9ca093531f80, image=dde, name=nervous_leavitt)
2022-03-10T14:58:44.188935200-06:00 container exec_die ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a (execID=190378aaf466703d0ecca7d06f592e078567796fe66551d9effb9ca093531f80, exitCode=0, image=dde, name=nervous_leavitt)
```

## A failed example from inside a script using the same single quotes in the above example.

Relevant lines in the script:

```sh
DOCKER_PATH='export PATH=/command:${PATH}'
EXEC_CMD="bash -c '$DOCKER_PATH; $@'"
```

Invocation:

```sh
./dde exec env
```

Here's the output. Notice the single quotes surrounding the command in this example. They're not on the successful attempt above. It also appears that there are "hidden" single quotes used by `docker exec`, and these new ones are confusing bash interpretation.

```
EXEC_CMD: bash -c 'export PATH=/command:${PATH}; env'
PATH=/command:${PATH};: -c: line 0: unexpected EOF while looking for matching `''
PATH=/command:${PATH};: -c: line 1: syntax error: unexpected end of file
```

Here's the events as reported by `docker events`

```
2022-03-10T14:57:37.739726700-06:00 container exec_create: bash -c 'export PATH=/command:${PATH}; env' ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a (execID=8523207ab15c5f985b545dd7284aeedb124203439f46c6efcd6a111395e904b0, image=dde, name=nervous_leavitt)
2022-03-10T14:57:37.754013500-06:00 container exec_start: bash -c 'export PATH=/command:${PATH}; env' ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a (execID=8523207ab15c5f985b545dd7284aeedb124203439f46c6efcd6a111395e904b0, image=dde, name=nervous_leavitt)
2022-03-10T14:57:37.813063000-06:00 container exec_die ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a (execID=8523207ab15c5f985b545dd7284aeedb124203439f46c6efcd6a111395e904b0, exitCode=1, image=dde, name=nervous_leavitt)
```

## A failed example from inside a script without using single quotes and escaping the "$" in "${PATH}".

Relevant lines in the script:

```sh
DOCKER_PATH='export PATH=/command:\${PATH}'
EXEC_CMD="bash -c $DOCKER_PATH; $@"
```

Invocation:

```sh
./dde exec env
```

Here's the output. The single quotes are gone, but now it appears that `export` is being run without arguments. This was an attempt to avoid single quotes

```
EXEC_CMD: bash -c export PATH=/command:\${PATH}; env
declare -x HOME="/root"
declare -x HOSTNAME="ec2832e8d244"
declare -x OLDPWD
declare -x PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
declare -x PWD="/root"
declare -x SHLVL="1"
declare -x TERM="xterm"
```

Here's the events as reported by `docker events`

```
2022-03-10T15:04:23.955484400-06:00 container exec_create: bash -c export PATH=/command:\${PATH}; env ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a (execID=dbfb7e33619038308c36601ca8102299d2f06c4a95107f08af0976904d49f3e3, image=dde, name=nervous_leavitt)
2022-03-10T15:04:23.969984300-06:00 container exec_start: bash -c export PATH=/command:\${PATH}; env ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a (execID=dbfb7e33619038308c36601ca8102299d2f06c4a95107f08af0976904d49f3e3, image=dde, name=nervous_leavitt)
2022-03-10T15:04:24.024787200-06:00 container exec_die ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a (execID=dbfb7e33619038308c36601ca8102299d2f06c4a95107f08af0976904d49f3e3, exitCode=0, image=dde, name=nervous_leavitt)
```

## A failed example from inside a script without using single quotes or escaping the "$" in "${PATH}".

Relevant lines in the script:

```sh
DOCKER_PATH='export PATH=/command:${PATH}'
EXEC_CMD="bash -c $DOCKER_PATH; $@"
```

Invocation:

```sh
./dde exec env
```

Here's the output.

```
EXEC_CMD: bash -c export PATH=/command:${PATH}; env
declare -x HOME="/root"
declare -x HOSTNAME="ec2832e8d244"
declare -x OLDPWD
declare -x PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
declare -x PWD="/root"
declare -x SHLVL="1"
declare -x TERM="xterm"
```

Here's the events as reported by `docker events`

```
2022-03-10T15:06:51.155668400-06:00 container exec_create: bash -c export PATH=/command:${PATH}; env ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a (execID=82a0baf0873f574ef59eda15b49ffa301d745ba0b015dfbab971f27e5e2f776d, image=dde, name=nervous_leavitt)
2022-03-10T15:06:51.171601600-06:00 container exec_start: bash -c export PATH=/command:${PATH}; env ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a (execID=82a0baf0873f574ef59eda15b49ffa301d745ba0b015dfbab971f27e5e2f776d, image=dde, name=nervous_leavitt)
2022-03-10T15:06:51.234342500-06:00 container exec_die ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a (execID=82a0baf0873f574ef59eda15b49ffa301d745ba0b015dfbab971f27e5e2f776d, exitCode=0, image=dde, name=nervous_leavitt)
```

### WTF, here's the original working example and the above non-working one . They both logged the same command string to Docker Events

```
2022-03-10T14:58:44.112109700-06:00 container exec_create: bash -c export PATH=/command:${PATH}; env ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a (execID=190378aaf466703d0ecca7d06f592e078567796fe66551d9effb9ca093531f80, image=dde, name=nervous_leavitt)
2022-03-10T15:06:51.155668400-06:00 container exec_create: bash -c export PATH=/command:${PATH}; env ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a (execID=82a0baf0873f574ef59eda15b49ffa301d745ba0b015dfbab971f27e5e2f776d, image=dde, name=nervous_leavitt)
```

## Using curl

...and I see multiple problems.

* Multiple bash shells needing their own double and single quotes.
* bash can't escape single quotes.
* the JSON also needs its own double and single quotes.
* Commands are sent in JSON form like `CMD` in the Dockerfile.
  * How you break up the command string makes a difference.
     * [ "more than one way to do it" ]
     * [ "more" "than" "one" "way" "to" "do" "it" ]
  * That's why the behavior was different despite the commands looking the same in the Docker Events log.

### Create the exec instance

Here's the JSON payload we need to create an exec instance with the command we want to run.

```json
{"AttachStdin": false, "AttachStdout": true, "AttachStderr": true, "DetachKeys": "ctrl-p,ctrl-q", "Tty": false, "Cmd": [ "bash", "-c",  "export PATH=/command:${PATH}; env" ]}
```

Take note of the `Cmd` array above:

`[ "bash", "-c",  "export PATH=/command:${PATH}; env" ]`

 Following the JSON form for Dockerfile's `CMD`, we have `[ command, arg1, arg2 ]`. 

In this case:

* command is `bash`
* arg1 is `-c`
* arg2 is the entirety of commands we want to pass to the new `bash` instance



These were helpful for trouble shooting requests.

* `-i`: print response
* `-L`: follow redirect

This one didn't work. `${PATH}` got interpolated in the local shell.

```sh
#curl -i -XPOST --unix-socket /var/run/docker.sock -d "{\"AttachStdin\": false, \"AttachStdout\": true, \"AttachStderr\": true, \"DetachKeys\": \"ctrl-p,ctrl-q\", \"Tty\": false, \"Cmd\": [ \"bash\", \"-c\",  \"export PATH=/command:${PATH}; env\" ]}" -H "Content-Type: application/json" "http://localhost/containers/ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a/exec"
```

This one worked fine.

```sh
curl -i -XPOST --unix-socket /var/run/docker.sock -d '{"AttachStdin": false, "AttachStdout": true, "AttachStderr": true, "DetachKeys": "ctrl-p,ctrl-q", "Tty": false, "Cmd": [ "bash", "-c",  "export PATH=/command:${PATH}; env" ]}' -H "Content-Type: application/json" "http://localhost/containers/ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a/exec"
```

Here's the output.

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

### Start the exec instance

Use the Id in the response above to start a new exec instance.

Here's the JSON payload we need to start an exec instance.

```json
{"Detach": false, "Tty": false}
```

Here's the curl statement to start the exec instance.

```sh
curl -i -XPOST --output - --unix-socket /var/run/docker.sock -d '{"Detach": false, "Tty": false}' -H "Content-Type: application/json" "http://localhost/exec/0f8f4961f0700d344d203760fb6a42711006dc6c2e0813c524c3a2a6783a76c2/start"
```

Here's the output. The output is binary, and appears to have some non printable characters in it.

```
HTTP/1.1 200 OK
Api-Version: 1.41
Content-Type: application/vnd.docker.raw-stream
Docker-Experimental: true
Ostype: linux
Server: Docker/20.10.12 (linux)
  1 #!/usr/bin/env bash

  1 #!/usr/bin/env bash·
�HOSTNAME=ec2832e8d244
  1 #!/usr/bin/env bash
PWD=/root
HOME=/root
SHLVL=1
PATH=/command:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
_=/usr/bin/env
```

### Inspect an exec instance

```sh
curl -XGET --unix-socket /var/run/docker.sock "http://localhost/exec/0f8f4961f0700d344d203760fb6a42711006dc6c2e0813c524c3a2a6783a76c2/json" | jq
```

Here's the output.

```
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   411    0   411    0     0   200k      0 --:--:-- --:--:-- --:--:--  200k
{
  "ID": "0f8f4961f0700d344d203760fb6a42711006dc6c2e0813c524c3a2a6783a76c2",
  "Running": false,
  "ExitCode": null,
  "ProcessConfig": {
    "tty": false,
    "entrypoint": "bash",
    "arguments": [
      "-c",
      "export PATH=/command:${PATH}; env"
    ],
    "privileged": false
  },
  "OpenStdin": false,
  "OpenStderr": true,
  "OpenStdout": true,
  "CanRemove": false,
  "ContainerID": "ec2832e8d244ad1954fa877f33de503f949c9e59f6768ce49494245a58866b0a",
  "DetachKeys": "EBE=",
  "Pid": 0
}
```

# References

* [docker events](https://docs.docker.com/engine/reference/commandline/events/)
* [Proposal: additional logging options for docker exec #8662](https://github.com/moby/moby/issues/8662)
* [docker docs: Exec](https://docs.docker.com/engine/api/v1.41/#tag/Exec)