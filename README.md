# ДЗ 3. SSH

Репозиторий — [ozzzpo/ssh-homework](https://github.com/ozzzpo/ssh-homework).

## 1. Ключи

На Windows в Git Bash уже есть ssh.

```console
$ ssh -V
OpenSSH_9.7p1, OpenSSL 3.2.1 30 Jan 2024
```

`id_ed25519` у меня уже был, поэтому для дз сделал отдельную пару. Приватный ключ защитил случайной парольной фразой.

```bash
ssh-keygen -t ed25519 -a 100 -C ssh-homework -f ~/.ssh/id_ed25519_ssh_homework
```

Проверил, что с пустой фразой приватный ключ не открывается.

```console
$ ssh-keygen -y -P '' -f ~/.ssh/id_ed25519_ssh_homework 2>&1 | cut -d' ' -f4-
incorrect passphrase supplied to decrypt private key
```

## 2. GitHub

В Settings → SSH and GPG keys → New SSH key добавил содержимое `~/.ssh/id_ed25519_ssh_homework.pub`. Тип — Authentication Key.

```text
You have successfully added the key 'ssh-homework'.
```

Сверил отпечаток ключа на компьютере и в GitHub.

```console
$ ssh-keygen -lf ~/.ssh/id_ed25519_ssh_homework.pub
256 SHA256:+VT7Y/XWLD+Jcv8zjAPvORzd9TyC1NYFW4rzIlzFgUk ssh-homework (ED25519)
```

В настройках GitHub:

```text
ssh-homework
SHA256:+VT7Y/XWLD+Jcv8zjAPvORzd9TyC1NYFW4rzIlzFgUk
Added on Dec 18, 2026
```

## 3. Проверка подключения

Запустил ssh-agent и добавил ключ на 10 минут. Парольную фразу передал через `SSH_ASKPASS`. Повторно вводить её для clone и push не пришлось.

```console
$ eval "$(ssh-agent -s)"
Agent pid 846
$ ssh-add -t 600 ~/.ssh/id_ed25519_ssh_homework
Identity added: …/id_ed25519_ssh_homework (ssh-homework)
Lifetime set to 600 seconds
$ ssh-add -l
256 SHA256:+VT7Y/XWLD+Jcv8zjAPvORzd9TyC1NYFW4rzIlzFgUk ssh-homework (ED25519)
```

Чтобы случайно не подключиться старым ключом, явно указал новый через `-i` и включил `IdentitiesOnly`. С `BatchMode=yes` ssh не может запросить пароль. Ключ сервера сверил с [отпечатком на сайте GitHub](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints).

Команды для повторной проверки (без пути к моему временному файлу known_hosts и таймаута):

```console
$ ssh -T git@github.com -F /dev/null -o BatchMode=yes -o IdentitiesOnly=yes -i ~/.ssh/id_ed25519_ssh_homework
Hi ozzzpo! You've successfully authenticated, but GitHub does not provide shell access.
$ export GIT_SSH_COMMAND="ssh -F /dev/null -o BatchMode=yes -o IdentitiesOnly=yes -i ~/.ssh/id_ed25519_ssh_homework"
```

GitHub узнал мой аккаунт. [Код возврата 1 здесь ожидаемый](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/testing-your-ssh-connection) — GitHub не даёт доступ к командной оболочке.

## 4. Работа с репозиторием

Создал на GitHub пустой репозиторий, поэтому при клонировании есть предупреждение.

```console
$ git clone git@github.com:ozzzpo/ssh-homework.git
Cloning into 'ssh-homework'...
warning: You appear to have cloned an empty repository.
$ cd ssh-homework
$ git remote -v
origin  git@github.com:ozzzpo/ssh-homework.git (fetch)
origin  git@github.com:ozzzpo/ssh-homework.git (push)
```

Добавил README, сделал первый коммит и запушил его.

```console
$ git add README.md
$ git commit -m "init"
[main (root-commit) b0ed018] init
 1 file changed, 88 insertions(+)
 create mode 100644 README.md
$ git push -u origin main
To github.com:ozzzpo/ssh-homework.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

Сразу после пуша сравнил хеши локально и на GitHub.

```console
$ git rev-parse HEAD
b0ed018e33d0e463ac5678de35291cc8e3bec97d
$ git ls-remote origin refs/heads/main
b0ed018e33d0e463ac5678de35291cc8e3bec97d    refs/heads/main
```

Хеши совпали. [Первый коммит](https://github.com/ozzzpo/ssh-homework/commit/b0ed018e33d0e463ac5678de35291cc8e3bec97d) в main, вывод команд добавил следующим коммитом.
