# Why doesn't docker exec work the same in a script as it does on the command line when using quotes?

I've run into an issue where a doubly and singley quoted `bash -c` command will run fine with `docker exec` on the command line. But when run inside a script, the gaping maw of Bash Quotes Hell swallows me whole.

I felt a need to see what was being sent to `dockerd` in its rawest possible form. I discovered `docker events` while researching this. The experiments below require two terminal sessions.

1. One session running `docker events` to log out requests sent to the `dockerd` unix socket.
2. Another session for running the commands below and examing output.

Many of the experiments are based on an early version of the `dde` command in this repository. Each attempt slightly altered how the command for `docker exec` was being generated. 

Also, there was an `echo` statement to dump out the command string being passed to `docker exec`. Those lines start with `EXEC_CMD: `.

On the first pass of this article, I wasn't even considering using `curl`, but around the 3rd or 4th pass, I realized I could use the Exec Instance ID from the Docker Event logs to query for more detailed information about the Exec Instance. This allowed me to see how the command was prepared.

## Prepartion

Start a generic DDE container with the `dde` command in its project directory. Capture its ID in a variable. 

This assumes that a DDE docker image has already been built, and the docker daemon is running.

```sh
DDE_ID=$(./dde start dde)
echo $DDE_ID
```

Output:

```
216e626bf60550b9d9fc0ca28051d673f24ea3f277ebc71ccc82ea5a77452960
```

Here's the events as reported by `docker events`

```
2022-03-11T16:48:24.631674600-06:00 container create 216e626bf60550b9d9fc0ca28051d673f24ea3f277ebc71ccc82ea5a77452960 (image=dde, name=stupefied_swartz)
2022-03-11T16:48:24.690127800-06:00 network connect 174c92023d626677890e86343470ef750dcf969d88683b41da7f619b90213d4d (container=216e626bf60550b9d9fc0ca28051d673f24ea3f277ebc71ccc82ea5a77452960, name=bridge, type=bridge)
2022-03-11T16:48:26.677388200-06:00 container start 216e626bf60550b9d9fc0ca28051d673f24ea3f277ebc71ccc82ea5a77452960 (image=dde, name=stupefied_swartz)
```

## A working example from the command line

```sh
docker exec $DDE_ID bash -c 'export PATH=/command:${PATH}; env'
```

Here's the output.

```
HOSTNAME=216e626bf605
PWD=/root
HOME=/root
SHLVL=1
PATH=/command:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
_=/usr/bin/env
```

Here's the events as reported by `docker events`

```
2022-03-11T17:03:20.990915800-06:00 container exec_create: bash -c export PATH=/command:${PATH}; env 216e626bf60550b9d9fc0ca28051d673f24ea3f277ebc71ccc82ea5a77452960 (execID=22429260c252a1c8461ad22ef34e2105e2c722504b836e713041e445a600cfeb, image=dde, name=stupefied_swartz)
2022-03-11T17:03:21.005790500-06:00 container exec_start: bash -c export PATH=/command:${PATH}; env 216e626bf60550b9d9fc0ca28051d673f24ea3f277ebc71ccc82ea5a77452960 (execID=22429260c252a1c8461ad22ef34e2105e2c722504b836e713041e445a600cfeb, image=dde, name=stupefied_swartz)
2022-03-11T17:03:21.068411700-06:00 container exec_die 216e626bf60550b9d9fc0ca28051d673f24ea3f277ebc71ccc82ea5a77452960 (execID=22429260c252a1c8461ad22ef34e2105e2c722504b836e713041e445a600cfeb, exitCode=0, image=dde, name=stupefied_swartz)
```

Grab the execID from the events log above, and take a look at the ProcessConfig for the Exec instance.

```sh
EXEC_ID=22429260c252a1c8461ad22ef34e2105e2c722504b836e713041e445a600cfeb
curl -s -XGET --unix-socket /var/run/docker.sock "http://localhost/exec/${EXEC_ID}/json" | jq '.ProcessConfig'
```

```json
{
  "tty": false,
  "entrypoint": "bash",
  "arguments": [
    "-c",
    "export PATH=/command:${PATH}; env"
  ],
  "privileged": false
}
```

## A failed example from inside a script using the same single quotes in the above example.

Relevant lines in the `command/exec` script:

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
2022-03-11T17:10:44.055304300-06:00 container exec_create: bash -c 'export PATH=/command:${PATH}; env' 216e626bf60550b9d9fc0ca28051d673f24ea3f277ebc71ccc82ea5a77452960 (execID=0c19c23bac60423ca8c4969e18219bfc99969df54f81e9a762314424e1885bed, image=dde, name=stupefied_swartz)
2022-03-11T17:10:44.069961400-06:00 container exec_start: bash -c 'export PATH=/command:${PATH}; env' 216e626bf60550b9d9fc0ca28051d673f24ea3f277ebc71ccc82ea5a77452960 (execID=0c19c23bac60423ca8c4969e18219bfc99969df54f81e9a762314424e1885bed, image=dde, name=stupefied_swartz)
2022-03-11T17:10:44.136292000-06:00 container exec_die 216e626bf60550b9d9fc0ca28051d673f24ea3f277ebc71ccc82ea5a77452960 (execID=0c19c23bac60423ca8c4969e18219bfc99969df54f81e9a762314424e1885bed, exitCode=1, image=dde, name=stupefied_swartz)
```

Grab the execID from the events log above, and take a look at the ProcessConfig for the Exec instance.

```sh
EXEC_ID=0c19c23bac60423ca8c4969e18219bfc99969df54f81e9a762314424e1885bed
curl -s -XGET --unix-socket /var/run/docker.sock "http://localhost/exec/${EXEC_ID}/json" | jq '.ProcessConfig'
```

```json
{
  "tty": true,
  "entrypoint": "bash",
  "arguments": [
    "-c",
    "'export",
    "PATH=/command:${PATH};",
    "env'"
  ],
  "privileged": false
}
```

Yuck! The arguments to `bash` were simply split on spaces. `"'export"` and `"env'"` each have a lonely single quote in them. Now the "unexpected EOF" and "syntax error" messages make sense.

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
declare -x HOSTNAME="216e626bf605"
declare -x OLDPWD
declare -x PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
declare -x PWD="/root"
declare -x SHLVL="1"
declare -x TERM="xterm"
```

Here's the events as reported by `docker events`

```
2022-03-11T17:17:03.580297100-06:00 container exec_create: bash -c export PATH=/command:\${PATH}; env 216e626bf60550b9d9fc0ca28051d673f24ea3f277ebc71ccc82ea5a77452960 (execID=9b60e180754a946927f991e4062b8fbe6ff096ccf109d56967dac1532cb2e8b1, image=dde, name=stupefied_swartz)
2022-03-11T17:17:03.595046500-06:00 container exec_start: bash -c export PATH=/command:\${PATH}; env 216e626bf60550b9d9fc0ca28051d673f24ea3f277ebc71ccc82ea5a77452960 (execID=9b60e180754a946927f991e4062b8fbe6ff096ccf109d56967dac1532cb2e8b1, image=dde, name=stupefied_swartz)
2022-03-11T17:17:03.662030300-06:00 container exec_die 216e626bf60550b9d9fc0ca28051d673f24ea3f277ebc71ccc82ea5a77452960 (execID=9b60e180754a946927f991e4062b8fbe6ff096ccf109d56967dac1532cb2e8b1, exitCode=0, image=dde, name=stupefied_swartz)
```

Grab the execID from the events log above, and take a look at the ProcessConfig for the Exec instance.

```sh
EXEC_ID=9b60e180754a946927f991e4062b8fbe6ff096ccf109d56967dac1532cb2e8b1
curl -s -XGET --unix-socket /var/run/docker.sock "http://localhost/exec/${EXEC_ID}/json" | jq '.ProcessConfig'
```

```json
{
  "tty": true,
  "entrypoint": "bash",
  "arguments": [
    "-c",
    "export",
    "PATH=/command:\\${PATH};",
    "env"
  ],
  "privileged": false
}
```

We can guess why it looks like `export` is being run with no arguments. I bet if `"arguments"` looked like below it would have worked. In fact, that's exactly what `"arguments"` looked like in the original working example.

```json
  "arguments": [
    "-c",
    "export PATH=/command:\\${PATH}; env"
  ],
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
declare -x HOSTNAME="216e626bf605"
declare -x OLDPWD
declare -x PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
declare -x PWD="/root"
declare -x SHLVL="1"
declare -x TERM="xterm"
```

Here's the events as reported by `docker events`

```
2022-03-11T17:22:53.681556700-06:00 container exec_create: bash -c export PATH=/command:${PATH}; env 216e626bf60550b9d9fc0ca28051d673f24ea3f277ebc71ccc82ea5a77452960 (execID=ce085f9cca823a29d1563d49decf6e903ca5c445fa64af3336c6f5ae90ed384f, image=dde, name=stupefied_swartz)
2022-03-11T17:22:53.695652900-06:00 container exec_start: bash -c export PATH=/command:${PATH}; env 216e626bf60550b9d9fc0ca28051d673f24ea3f277ebc71ccc82ea5a77452960 (execID=ce085f9cca823a29d1563d49decf6e903ca5c445fa64af3336c6f5ae90ed384f, image=dde, name=stupefied_swartz)
2022-03-11T17:22:53.765032000-06:00 container exec_die 216e626bf60550b9d9fc0ca28051d673f24ea3f277ebc71ccc82ea5a77452960 (execID=ce085f9cca823a29d1563d49decf6e903ca5c445fa64af3336c6f5ae90ed384f, exitCode=0, image=dde, name=stupefied_swartz)
```

Grab the execID from the events log above, and take a look at the ProcessConfig for the Exec instance.

```sh
EXEC_ID=ce085f9cca823a29d1563d49decf6e903ca5c445fa64af3336c6f5ae90ed384f
curl -s -XGET --unix-socket /var/run/docker.sock "http://localhost/exec/${EXEC_ID}/json" | jq '.ProcessConfig'
```

```json
{
  "tty": true,
  "entrypoint": "bash",
  "arguments": [
    "-c",
    "export",
    "PATH=/command:${PATH};",
    "env"
  ],
  "privileged": false
}
```

Same problem as the experiment above

### Docker Events command strings match when "arguments" structure does not.

Here's the original working and last non working experiments' Docker Events log lines stacked on each other. The command strings in each match

```
2022-03-11T17:03:20.990915800-06:00 container exec_create: bash -c export PATH=/command:${PATH}; env 216e626bf60550b9d9fc0ca28051d673f24ea3f277ebc71ccc82ea5a77452960 (execID=22429260c252a1c8461ad22ef34e2105e2c722504b836e713041e445a600cfeb, image=dde, name=stupefied_swartz)
2022-03-11T17:22:53.681556700-06:00 container exec_create: bash -c export PATH=/command:${PATH}; env 216e626bf60550b9d9fc0ca28051d673f24ea3f277ebc71ccc82ea5a77452960 (execID=ce085f9cca823a29d1563d49decf6e903ca5c445fa64af3336c6f5ae90ed384f, image=dde, name=stupefied_swartz)
```

However the structure of `"arguments"` in the ProcessConfigs are very different.

Working original:

```json
  "arguments": [
    "-c",
    "export PATH=/command:${PATH}; env"
  ],
```

Last non-working:

```json
  "arguments": [
    "-c",
    "export",
    "PATH=/command:${PATH};",
    "env"
  ],
```

So maybe the path forward is using `curl` directly so we have control over the structure of `"arguments"`. Not sure what's really happening, but currently is seems that quotes in a bash script get stripped away before being passed to `docker exec`.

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
* arg2 is the entirety of commands we want to pass to the new `bash` instance.

We saw that that was the structure of the `"arguments"` array in the experiments above.

These were helpful for trouble shooting requests.

* `-i`: print response
* `-L`: follow redirect

This one didn't work. `${PATH}` got interpolated in the local shell.

```sh
#curl -i -XPOST --unix-socket /var/run/docker.sock -d "{\"AttachStdin\": false, \"AttachStdout\": true, \"AttachStderr\": true, \"DetachKeys\": \"ctrl-p,ctrl-q\", \"Tty\": false, \"Cmd\": [ \"bash\", \"-c\",  \"export PATH=/command:${PATH}; env\" ]}" -H "Content-Type: application/json" "http://localhost/containers/${DDE_ID}/exec"
```

This one worked fine.

```sh
curl -i -XPOST --unix-socket /var/run/docker.sock -d '{"AttachStdin": false, "AttachStdout": true, "AttachStderr": true, "DetachKeys": "ctrl-p,ctrl-q", "Tty": false, "Cmd": [ "bash", "-c",  "export PATH=/command:${PATH}; env" ]}' -H "Content-Type: application/json" "http://localhost/containers/${DDE_ID}/exec"
```

Here's the output.

```
Api-Version: 1.41
Content-Type: application/json
Date: Fri, 11 Mar 2022 23:46:50 GMT
Docker-Experimental: true
Ostype: linux
Server: Docker/20.10.12 (linux)
Transfer-Encoding: chunked

{"Id":"c8e52d399e6eea528849bbbb10e0c08e1da0746d32da969b58379157c3a9ca96"}
```

### Start the exec instance

Use the Id in the response above to start a new exec instance.

Here's the JSON payload we need to start an exec instance.

```json
{"Detach": false, "Tty": false}
```

Here's the curl statement to start the exec instance.

```sh
EXEC_ID=c8e52d399e6eea528849bbbb10e0c08e1da0746d32da969b58379157c3a9ca96
curl -i -XPOST --output - --unix-socket /var/run/docker.sock -d '{"Detach": false, "Tty": false}' -H "Content-Type: application/json" "http://localhost/exec/${EXEC_ID}/start"
```

Here's the output. The output is binary, and appears to have some non printable characters in it. But hey! It's got `/command` in the `PATH`!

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

### Try another one

Let's make another one, but capture the Exec Id in a variable. We'll silence the extra info by removing `-i` and adding `-s` to `curl`.

```sh
EXEC_ID=$(curl -s -XPOST --unix-socket /var/run/docker.sock -d '{"AttachStdin": false, "AttachStdout": true, "AttachStderr": true, "DetachKeys": "ctrl-p,ctrl-q", "Tty": false, "Cmd": [ "bash", "-c",  "export PATH=/command:${PATH}; env" ]}' -H "Content-Type: application/json" "http://localhost/containers/${DDE_ID}/exec" | jq -r ".Id")
echo $EXEC_ID
```

Now run it. We'll also need `-r` for `jq` to remove double quotes from `Id`.

```sh
curl -s -XPOST --output - --unix-socket /var/run/docker.sock -d '{"Detach": false, "Tty": false}' -H "Content-Type: application/json" "http://localhost/exec/${EXEC_ID}/start"
```

Here's the output:

```
�HOSTNAME=216e626bf605
PWD=/root
HOME=/root
SHLVL=1
PATH=/command:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
_=/usr/bin/env
```

### Inspect an exec instance

This is a great little insight I came across while RTFMing after the first couple times through this article. I went back and used it to glean more information from the original experiments.

```sh
curl -s -XGET --unix-socket /var/run/docker.sock "http://localhost/exec/${EXEC_ID}/json" | jq
```

Here's the output.

```json
{
  "ID": "696b3971de31245cdc1bfdecc645d4589b41ef4a95662d445a1206e373c8809c",
  "Running": false,
  "ExitCode": 0,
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
  "ContainerID": "216e626bf60550b9d9fc0ca28051d673f24ea3f277ebc71ccc82ea5a77452960",
  "DetachKeys": "EBE=",
  "Pid": 53321
}
```

# References

* [docker events](https://docs.docker.com/engine/reference/commandline/events/)
* [Proposal: additional logging options for docker exec #8662](https://github.com/moby/moby/issues/8662)
* [docker docs: Exec](https://docs.docker.com/engine/api/v1.41/#tag/Exec)