## Privileges

Please don't run `mangband` as `root`. We recommend creating a separate user/group, e.g. `mangband:mangband`.

## Init scripts

In `dist/init` directory of the repository you can find sample scripts for various init systems.

Pick one most suitable for your environment and **edit it**.

## Killing

Currently, the only way to stop the server gracefully is to send it 5 SIGINT signals.

```
kill -2 $PID
kill -2 $PID
kill -2 $PID
kill -2 $PID
kill -2 $PID
```

Alternatively you can issue "shutdown" command over console interface.