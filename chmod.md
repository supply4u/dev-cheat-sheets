# chmod cheat sheet

## How the numbers work

Add up the permissions for each group: **read = 4, write = 2, execute = 1**.

The three digits are owner, group, everyone else. So `754` means the owner gets 7 (4+2+1), the group gets 5 (4+1), and everyone else gets 4.

| Digit | Permissions |
| --- | --- |
| 7 | `rwx` |
| 6 | `rw-` |
| 5 | `r-x` |
| 4 | `r--` |
| 3 | `-wx` |
| 2 | `-w-` |
| 1 | `--x` |
| 0 | `---` |

## Which mode to use

| Mode | Looks like | Good for |
| --- | --- | --- |
| `400` | `r--------` | A key nobody should edit, such as an AWS `.pem` file |
| `600` | `rw-------` | SSH private keys, `.env` files |
| `640` | `rw-r-----` | Config a service's group needs to read |
| `644` | `rw-r--r--` | Normal files, web pages |
| `664` | `rw-rw-r--` | Files a team edits together |
| `700` | `rwx------` | `~/.ssh`, private scripts |
| `750` | `rwxr-x---` | Folders shared with one group |
| `755` | `rwxr-xr-x` | Folders, scripts and programs anyone can run |
| `775` | `rwxrwxr-x` | Folders a team writes to |
| `777` | `rwxrwxrwx` | Almost never. Anyone on the machine can change it |

If `777` "fixes" something, the real problem is usually the wrong owner. Check with `ls -l` and use `chown`.

## On a folder, the letters mean something else

| Permission | On a file | On a folder |
| --- | --- | --- |
| `r` | Read it | List the names inside |
| `w` | Change it | Add, rename and delete files inside |
| `x` | Run it | Enter it and reach the files inside |

That's why folders need `x`: with `644` on a folder, you can't open anything in it.

## Symbolic mode

| Goal | Command |
| --- | --- |
| Make a script runnable | `chmod +x script.sh` |
| Take write access from group and others | `chmod go-w file` |
| Let the owner read and write, nobody else | `chmod u=rw,go= file` |
| Add execute to folders only, through a whole tree | `chmod -R a+X folder` |

Capital `X` adds execute to folders, and to files that someone can already execute. It leaves plain files alone.

## Fix a whole website folder

`chmod -R 755` makes every file executable. Set folders and files separately:

```sh
find public -type d -exec chmod 755 {} +
find public -type f -exec chmod 644 {} +
```

## Read more

- [chmod calculator](https://devarmory.org/chmod-calculator/)
- [Fixing "unprotected private key file"](https://devarmory.org/errors/ssh-unprotected-private-key-file/)
- [Why chmod 777 is risky](https://devarmory.org/guides/chmod-777-security-risks/)
