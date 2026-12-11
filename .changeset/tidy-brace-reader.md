---
type: Fixed
pr: 7016
---
**The secret-read guard scans the `$( )`, backtick, `<( )` and `>( )` commands in a `${…}` word** — `echo ${x-$(cat .env)}`, ``echo ${x-`cat .env`}`` and `echo ${x-<(cat .env)}` were allowed: the guard's plain reading took such a `${…}` as text up to its first `}`. A command holding a `${…}` whose text before that `}` holds a quote, a backslash, a backtick, a `$(`, a `<(`, a `>(` or another `${` is now also checked under the bash, zsh and dash readings, and a `hooks.secret_read_exempt` exemption no longer holds on a line whose `${…}` word holds a `$( )`, backtick, `<( )` or `>( )` command or an arithmetic `$((…))`. (#6115)
