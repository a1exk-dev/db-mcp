# Ways to keep credentials from an agent that runs as the user

This document answers the research ticket [Ways to keep credentials from an agent that runs as the user](https://github.com/a1exk-dev/db-mcp/issues/4). It gives facts and a comparison. It makes no decision.

## Summary

The threat is a coding agent with a shell. The agent runs as the OS user of the developer, and it can write and start scripts.

- **Only a different security identity separates db-mcp from the agent on all 3 systems.** The identity is a different OS user, or a different machine. The user needs administrator rights one time to make a different OS user.
- **The OS credential stores do not separate programs of the same user on Linux and Windows.** A script of the user can read an unlocked Secret Service item, a Credential Manager item, or a DPAPI blob. The macOS Keychain can separate programs, but only with a signed db-mcp program and a user who denies false prompts.
- **A container is not a boundary when the agent can control the container engine.** In that case the agent can read the files of the container. On Linux, access to the `docker` group also gives root rights. Those rights also defeat a separate OS user.
- **An encrypted file protects only data at rest.** The agent can read the password or the decrypted data when db-mcp runs as the same user.
- **The approval of a config needs its own protection.** A local web page or a command that asks for no secret accepts an approval from the agent. The approval must need something that the agent cannot supply, for example an administrator prompt.
- **The MCP connection is not the main problem.** Another process of the user can send the same queries as the agent. The field rules then also apply to that process. The connection must never carry a credential or an approval without authentication.

## How to read this document

- A link after a statement gives its source.
- **Inference** marks a conclusion from the sources. No source states it directly.
- **Not verified** marks a statement without a primary source or a test.
- **Local test** marks a test with synthetic data on one Linux computer, with Yama `ptrace_scope` set to `1`. No test ran on macOS or Windows.
- "The same user" means a process with the OS user of the developer, without administrator rights.

## Comparison of the mechanisms

| Mechanism | Can the same user read the secret? | Can the same user replace the approved config or the program? | Setup |
|---|---|---|---|
| Separate OS user with a service | No, if the agent has no path to administrator rights | No, if a different OS user owns these files | Administrator rights one time, on each system |
| Separate OS user through `sudo`, no service (Linux, macOS) | No, with the same condition | No, with the same condition | Administrator rights one time, one `sudoers` rule |
| Container that the user controls | Yes | Yes | A container engine |
| Container that only an administrator controls | No (inference) | No (inference) | Administrator rights, a container engine, and no engine access for the developer |
| Secret Service (Linux) | Yes, when unlocked | The store does not protect files | None on most desktops. A server often has no store (not verified) |
| Credential Manager and DPAPI (Windows) | Yes | The stores do not protect files | None |
| Keychain with a signed app (macOS) | No without a prompt, under the conditions below | Only if the program lives in a protected folder | Apple signing for the project. None for the user |
| Encrypted file with a password | At rest: no. While db-mcp runs: yes | Yes. db-mcp can detect a changed file, but not a changed db-mcp | A password at each start |
| db-mcp on a different machine or VM | No, if the agent has no login there | No, with the same condition | A machine, a network connection, and client authentication |
| Agent in a container or VM | No, if the secret is not in the sandbox | No, with the same condition | The user changes the way the agent starts |

The secret also has these exposure points when db-mcp runs as the same user:

| Exposure point | Linux | macOS | Windows |
|---|---|---|---|
| File on disk | Readable | Readable | Readable |
| Command line | Readable by all users by default | Readable | Readable |
| Environment | Readable, unless the process is not dumpable | Readable, unless the kernel marks the process as restricted | Readable (inference) |
| Memory | Yama `1` blocks a sibling process, but not a parent process | Blocked for a hardened program. Else possible | Readable (inference) |

The sections below give the sources and the conditions.

## Process limits between programs of the same user

### Linux

- `/proc/<pid>/cmdline` [holds the complete command line](https://man7.org/linux/man-pages/man5/proc_pid_cmdline.5.html). By default, [everybody can access all `/proc/<pid>` directories](https://man7.org/linux/man-pages/man5/proc.5.html). The mount option `hidepid` changes this.
- `/proc/<pid>/environ` needs the [`PTRACE_MODE_READ` check](https://man7.org/linux/man-pages/man5/proc_pid_environ.5.html). `/proc/<pid>/mem` needs the [`PTRACE_MODE_ATTACH` check](https://man7.org/linux/man-pages/man5/proc_pid_mem.5.html).
- The [ptrace check](https://man7.org/linux/man-pages/man2/ptrace.2.html) compares user IDs and group IDs. It also denies access when the target is not dumpable and the caller has no `CAP_SYS_PTRACE`.
- With Yama mode `0`, a process can attach to [any dumpable process of the same user](https://docs.kernel.org/admin-guide/LSM/Yama.html). With mode `1`, the process needs a relationship, for example parent and child.
- Yama checks [only the attach mode](https://github.com/torvalds/linux/blob/master/security/yama/yama_lsm.c). Thus mode `1` does not protect the environment.
- Local test: a sibling process read the environment and the command line, but not the memory. A parent process read the memory of its child.
- A process can [make itself not dumpable](https://man7.org/linux/man-pages/man2/PR_SET_DUMPABLE.2const.html). Local test: this blocked the environment and the memory for a sibling process. It did not block the command line.
- Inference: this hardening does not stop an agent that starts db-mcp itself. The agent controls the loader variables, the start command, and the files before db-mcp can protect itself.

### macOS

- Without root rights, a process needs equal user IDs for a task port. The target also [must not have changed its credentials](https://github.com/apple-oss-distributions/xnu/blob/main/bsd/kern/kern_proc.c). See `task_for_pid_posix_check`. This check is necessary, but other checks follow.
- Apple says that a debugger [cannot get the task port of a process without the `Get task allow` entitlement](https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.security.cs.debugger). System Integrity Protection protects that process.
- The [Hardened Runtime](https://developer.apple.com/documentation/security/hardened-runtime) protects against code injection, library hijacking, and memory tampering. The developer of a program must enable it when signing.
- The kernel source [returns the environment of a process of the same user](https://github.com/apple-oss-distributions/xnu/blob/main/bsd/kern/kern_sysctl.c), unless the target is `cs_restricted`. See `sysctl_procargsx`. The same call returns the command line.
- Not verified: whether the Hardened Runtime alone sets `cs_restricted` on all current versions.
- Inference: a script in Node.js or Python has the identity of its interpreter. The user can run other scripts with the same interpreter.

### Windows

- `OpenProcess` checks the access right against the [security descriptor of the process](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-openprocess). `SeDebugPrivilege` skips this check.
- A caller needs `PROCESS_VM_READ` to [read the memory of a process](https://learn.microsoft.com/en-us/windows/win32/api/memoryapi/nf-memoryapi-readprocessmemory).
- Inference: the default descriptor gives these rights to the same user. A program can set a stricter descriptor, but the same user owns the process and can start a changed copy.
- Microsoft says that `SeDebugPrivilege` is necessary for [full access to another process](https://learn.microsoft.com/en-us/windows/win32/procthread/process-security-and-access-rights). Do not read this as a block on read access between processes of the same user (inference).
- Any caller of WMI can ask for the [`CommandLine` of a process](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-process). Not verified: which processes of other users this property shows.
- Microsoft lists the [user boundary and the process boundary](https://www.microsoft.com/en-us/msrc/windows-security-servicing-criteria) as boundaries that it services. The process boundary speaks of an "unauthorized" process. A process of the same user normally has the authorization (inference).

## Separate OS user with a service

db-mcp runs as its own OS user. That user owns the credentials, the approved config, and no other data. An administrator owns the program files.

### What the service protects

- Disk: file permissions block the developer user.
- Memory and environment: the ptrace check on Linux and the task port check on macOS need equal user IDs. On Windows, the user boundary applies.
- Command line: other users can still read it on Linux. Never put a secret there.
- Program and start command of the service: an administrator owns them. Microsoft says to give `SERVICE_CHANGE_CONFIG` [only to administrators](https://learn.microsoft.com/en-us/windows/win32/services/service-security-and-access-rights), because this right can change the program that the system runs.

### Setup on each system

| System | Service | Identity | Administrator rights |
|---|---|---|---|
| Linux | systemd system unit | `User=` or `DynamicUser=` | Root to install the unit |
| macOS | launchd daemon | [`UserName` key](https://keith.github.io/xcode-man-pages/launchd.plist.5.html) | Root. [Root must own global daemon files](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPSystemStartup/Chapters/CreatingLaunchdJobs.html) |
| Windows | Windows service | [Virtual account](https://learn.microsoft.com/en-us/windows/win32/api/winsvc/nf-winsvc-createservicew) `NT SERVICE\<name>` | [Administrator to create the service](https://learn.microsoft.com/en-us/windows/win32/services/service-security-and-access-rights) |

- systemd can give a credential to a service in [memory that the system does not swap, if possible](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html). Only the user of the service and root can read it. The same page warns against environment variables for secrets.
- A Windows virtual account [needs no password management](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-service-accounts).
- On macOS 13 and later, an app can register a daemon with [`SMAppService`](https://developer.apple.com/documentation/servicemanagement/smappservice), subject to user approval.
- Inference: an installer can do all these steps behind one administrator prompt. Daily use then needs no prompt.

### Variant without a service on Linux and macOS

The MCP client can start db-mcp as the other user through `sudo`. The connection stays stdio. This is an example rule and an example start command:

```text
# /etc/sudoers.d/db-mcp
alice ALL=(db-mcp) NOPASSWD: /usr/local/libexec/db-mcp ""

# start command in the MCP client
sudo -n -u db-mcp /usr/local/libexec/db-mcp
```

- `NOPASSWD` [removes the password question for the command](https://www.sudo.ws/docs/man/sudoers.man/) in the rule. The empty string permits no arguments.
- By default, [`env_reset` gives the command a new, minimal environment](https://www.sudo.ws/docs/man/sudoers.man/). This limits attacks through environment variables.
- Inference: the rule gives the agent only the right to start db-mcp. The agent can start db-mcp itself, and it gets the same answers as through the client.
- Inference: a set-group-ID program is similar, but the caller controls its environment. A set-group-ID program is [not dumpable by default](https://man7.org/linux/man-pages/man2/PR_SET_DUMPABLE.2const.html).
- Not verified: the behavior of `sudo` with stdio in each MCP client. Windows has no equal variant in the examined sources.

### What breaks this mechanism

The separation fails when the agent can get administrator rights without the user:

- **Docker group.** Docker warns that the group [grants root-level privileges](https://docs.docker.com/engine/install/linux-postinstall/). A container with the root directory of the host can [change the host files without restriction](https://docs.docker.com/engine/security/).
- **Cached `sudo`.** After a password, `sudo` asks no password for [5 minutes by default](https://www.sudo.ws/docs/man/sudoers.man/). The default record belongs to one terminal. Without a terminal, it belongs to the parent process. An operating system can change these defaults.
- Inference: an agent in the same terminal as the user can use that cached record. An agent in a different terminal normally cannot.
- **A general `NOPASSWD` rule.** The agent then has root rights directly.
- **polkit `*_keep` results.** polkit keeps the authorization for [a brief period, for example 5 minutes](https://www.freedesktop.org/software/polkit/docs/latest/polkit.8.html).
- **UAC.** Microsoft lists UAC as a defense-in-depth feature and [does not intend to service bypasses](https://www.microsoft.com/en-us/msrc/windows-security-servicing-criteria). Thus UAC between 2 tokens of the same administrator is weaker than a standard user account.
- **Administrator protection (Windows 11).** This feature uses a [separate, system-generated account for elevation](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/administrator-protection/). The page says that the feature is off by default.
- **WSL.** The command `wsl --user root` [starts a distribution as a selected user](https://learn.microsoft.com/en-us/windows/wsl/basic-commands). Inference: a separate Linux user inside WSL is not a boundary against an agent that can start `wsl.exe`. A Windows service does not have this problem.
- **A changed `sudo` command.** Inference: the agent can change the shell profile or `PATH`. It can then show a false password question and keep the password.

## Container

- The Docker daemon needs [root rights, unless the user selects Rootless mode](https://docs.docker.com/engine/security/). Docker says that only trusted users must control the daemon.
- `docker exec` [runs a new command in a running container](https://docs.docker.com/reference/cli/docker/container/exec/). Inference: an agent with engine access reads secrets, volumes, and environment variables this way. It can also replace the image, the volume, or the start command.
- Compose secrets are [files that Compose mounts from the host](https://docs.docker.com/compose/how-tos/use-secrets/). Inference: the source file stays readable to its owner. Compose secrets do not separate the container from the user who starts it.
- The default Podman secret driver stores a secret in a [read-protected file](https://docs.podman.io/en/latest/markdown/podman-secret-create.1.html). Inference: the user of rootless Podman owns this file.
- Rootless mode runs the daemon in a [user namespace](https://docs.docker.com/engine/security/rootless/). The OS user that owns a user namespace has [all capabilities in it](https://man7.org/linux/man-pages/man7/user_namespaces.7.html). Inference: rootless mode protects the host from the container. It does not protect the container from the user.
- Docker Desktop on macOS puts its [socket in the home folder of the user](https://docs.docker.com/desktop/setup/install/mac-permission-requirements/). Docker Desktop on Windows [runs without administrator rights](https://docs.docker.com/desktop/setup/install/windows-permission-requirements/) after the installation. Inference: the agent can control these engines too.
- Inference: a container protects db-mcp only when the developer user has no engine access. For many developers, this removes normal Docker use.

## OS credential stores

### Secret Service on Linux

- The specification [does not mandate any form of access control](https://specifications.freedesktop.org/secret-service/latest-single/). A service can permit access to items that another client unlocked.
- The GNOME Keyring FAQ says that [any application of the same user can read secrets in an unlocked keyring](https://wiki.gnome.org/Projects/GnomeKeyring/SecurityFAQ).
- [CVE-2018-19358](https://ubuntu.com/security/CVE-2018-19358) describes this access. The vendor disputes the CVE, because the security model forbids untrusted applications on the session bus.
- The command `secret-tool lookup` [prints a stored password](https://man.archlinux.org/man/secret-tool.1.en.txt).
- Not verified: the access prompts of KWallet.
- User-scoped `systemd-creds` data [decrypts in the context of that user](https://www.freedesktop.org/software/systemd/man/latest/systemd-creds.html). Inference: this also does not separate programs of the same user.

### Credential Manager and DPAPI on Windows

- `CryptProtectData` ties data to the user: [a user with the same logon credential can decrypt it](https://learn.microsoft.com/en-us/windows/win32/api/dpapi/nf-dpapi-cryptprotectdata). With `CRYPTPROTECT_LOCAL_MACHINE`, any user of the computer can decrypt it.
- Google states that DPAPI [does not protect against malicious applications that run as the user](https://security.googleblog.com/2024/07/improving-security-of-chrome-cookies-on.html). Chrome added an application-bound layer for this reason.
- The optional entropy of DPAPI is a second secret. Inference: db-mcp must store this value somewhere, so the problem stays the same.
- `CredRead` reads from [the credential set of the logon session](https://learn.microsoft.com/en-us/windows/win32/api/wincred/nf-wincred-credreadw). The page names no check of the calling program.
- A desktop app outside an AppContainer can [access all Credential Locker items of the user](https://learn.microsoft.com/en-us/windows/apps/develop/security/credential-locker).

### Keychain on macOS

macOS has [2 keychain implementations with different access models](https://developer.apple.com/documentation/technotes/tn3137-on-mac-keychains):

| Property | File-based keychain | Data protection keychain |
|---|---|---|
| Access control | [Access control list of trusted apps](https://developer.apple.com/documentation/security/access-control-lists) | [Access groups from signed entitlements](https://developer.apple.com/documentation/security/sharing-access-to-keychain-items-among-a-collection-of-apps) |
| Access by a different app | macOS asks the user: Deny, Allow, or Always Allow | The app is not in the group, thus it has no access |
| Use from a launchd daemon | Yes | No |
| Requirement | None for basic use | App-like bundle with a provisioning profile |
| Status | On the road to deprecation | Apple recommends it |

- Thus the Keychain really can separate programs of the same user. Secret Service, Credential Manager, and DPAPI cannot.
- The separation ends when the user clicks Allow in a false prompt. It also ends when the item permits [any application, with `security -A`](https://keith.github.io/xcode-man-pages/security.1.html).
- Inference: an item that the `security` tool creates and reads is open to each script that starts `security`.
- Inference: the program must be a signed native program with the Hardened Runtime. If Node.js or Python is the trusted app, each script of that interpreter has access.
- Inference: the Keychain protects the secret, not the approved config file. db-mcp can store a hash of the config in the Keychain.
- Not verified: whether a different program of the same user can delete an item and create a false one without a prompt.

## Encrypted file with a password

- A slow password hash such as [Argon2id](https://www.rfc-editor.org/rfc/rfc9106.txt) makes password guesses expensive. This protects a stolen or idle file.
- At runtime, db-mcp holds the key or the credentials in memory. The process limits above then apply.
- Inference: the agent can replace db-mcp or its start command, and the false program can ask for the password.
- Inference: authenticated encryption detects a changed config file. It does not prevent an old copy of the file, or a deleted file.
- A password in the environment or on the command line has the exposure points in the table above.
- The user must type the password at each start. An MCP client that starts db-mcp through stdio has no normal password question, because [stdin carries only MCP messages](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio).
- Inference: this mechanism adds value when a separate OS user also uses it. It then protects backups and stolen disks.

## Per-use consent of the user

Password managers use this pattern. The 1Password CLI asks for [biometrics, and a session ends after 10 minutes without use](https://www.1password.dev/cli/app-integration-security). On macOS and Linux, the authorization extends to sub-shells of the terminal.

- Inference: the agent normally runs commands below such a terminal. After one approval, the agent can then also use the authorization.
- Inference: this pattern gives a raw secret to the requesting process. It fits the approval of a config better than the protection of a database credential.

## Agent in a sandbox

This option changes the side of the agent and not the side of db-mcp.

- Claude Code says that its Bash sandbox [is not a security boundary](https://code.claude.com/docs/en/sandboxing). By default, its commands can read most files of the user, including many credentials. The page recommends a container or a virtual machine.
- On Windows, this Bash sandbox runs only in WSL2. Local MCP servers run outside the sandbox.
- Inference: db-mcp cannot enforce this option, because each agent and each user has a different setup.

## MCP connection

The current MCP revision is [2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28). It defines 2 standard transports and permits custom transports.

| Connection | Who can connect | Notes |
|---|---|---|
| stdio | Only the process that starts db-mcp | The client [starts the server as a subprocess](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio). By default, db-mcp then runs as the developer user. The agent can start a second copy |
| Unix socket | Linux: a process with [write permission on the socket](https://man7.org/linux/man-pages/man7/unix.7.html) and access to its folder | The server can read the user of the client with [`SO_PEERCRED`](https://man7.org/linux/man-pages/man7/unix.7.html) or [`LOCAL_PEERCRED`](https://github.com/apple-oss-distributions/xnu/blob/main/bsd/man/man4/unix.4) |
| Windows named pipe | A process that the [security descriptor of the pipe](https://learn.microsoft.com/en-us/windows/win32/ipc/named-pipe-security-and-access-rights) permits | The default gives full control to LocalSystem, administrators, and the creator. It gives read access to Everyone. A service thus must set its own descriptor |
| Localhost port with Streamable HTTP | Each local process of each local user (inference) | The server [must check `Origin`, and authentication is a recommendation](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http) |

- Portable programs [must not depend on socket permissions alone](https://man7.org/linux/man-pages/man7/unix.7.html), because some older BSD systems ignore them. Folder permissions are a second limit.
- MCP guidance for local servers recommends [stdio, or an authorization token, or a socket with limited access](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices).
- With a service, a small adapter can connect stdio to the socket or the pipe. The specification says that the [stdio message format also works over sockets](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio). The adapter holds no secret.
- The user ID of a peer does not tell the agent from the developer. Both have the same user ID (inference).
- Inference: a token for the client does not change this. The client stores the token in a file or in memory of the same user.
- Inference: another process of the same user can send queries, use up connections, and read results that the field rules permit. It cannot get a credential if db-mcp never returns one.
- Inference: the start command in the MCP client belongs to the user. The agent can point it to a false server. The false server can lie to the agent and the user, but it holds no credential.

## Approval of a config

The service can hold the approved config where the agent cannot write. The step that changes this config then becomes the target.

| Approval step | Can the agent do it alone? |
|---|---|
| Local web page or command without authentication | Yes. The agent can send the same request |
| Password that the user types into a program of the same user | The agent does not know the password, but it can imitate or watch the program (inference) |
| `sudo` or polkit | No, without a cached authorization. A false question is a risk |
| Windows UAC | By default, only Windows processes can access the [secure desktop](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/how-it-works). UAC is not a serviced boundary |
| macOS administrator or Touch ID question | Not verified for a request that a script of the user starts |

- Inference: the approval screen must show the content that db-mcp will use. Else the agent can change the file between the review and the approval.
- Inference: db-mcp must copy the approved content, or compare its hash. A path to the file in the repository is not sufficient.
- Inference: the agent can also start an approval and hope that the user accepts. The screen must show who or what asks, and which fields change.

## Paths around the credential store

- **False database server.** When the database server is down, a local user [can start a false server and read passwords](https://www.postgresql.org/docs/current/preventing-server-spoofing.html). PostgreSQL recommends TLS with a certificate check for TCP connections.
- By default, libpq [accepts any authentication method](https://www.postgresql.org/docs/current/libpq-connect.html) that the server asks for. The option `require_auth` limits the methods.
- Inference: this risk is real for a development database in Docker, because the agent can stop it and use its port. A separate OS user does not stop this attack. Not verified: the equal case for each MySQL driver.
- **Changed database address.** Inference: if the agent can change the host in an active config, db-mcp can send a credential to a server of the agent. The approval must include the address.
- **Logs and error messages.** Inference: a driver error can hold a connection string. db-mcp must remove it before the message goes to the agent.

## Effects of a separate OS user on database access

- A different user needs permission to read a SQLite file of the developer. WAL mode normally [needs write access to the `-shm` file or the folder](https://www.sqlite.org/wal.html).
- PostgreSQL peer authentication [uses the OS user name of the client](https://www.postgresql.org/docs/current/auth-peer.html). The service then connects as the service user, not as the developer.

## Open points

1. Does version 1 accept a developer user in the `docker` group, or with passwordless `sudo`? The separation then fails on Linux. db-mcp can detect these cases and warn.
2. Does the agent run inside WSL while db-mcp runs as a Windows service? The sources above do not show how the connection crosses that border.
3. Does db-mcp need support for a user without administrator rights? On Linux and Windows, no examined mechanism then protects the secret on the same machine (inference).
4. How does a service user read a SQLite file in the home folder of the developer?
5. A test on macOS and Windows must confirm the items with the mark "not verified" before the spec depends on them.
