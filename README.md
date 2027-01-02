# Lamalo AI in your terminal

Talk to **Sergio**, Lamalo AI's assistant, from your terminal. Sergio can search the web, make images and documents,
use the accounts you connected to Lamalo AI, call on your agents, and work with the files on your computer when you
allow it.

The same in one page: <https://lamalo-reboot.github.io/lamalo/>

Your conversations are saved in Lamalo AI, sorted by subject, and marked as coming from Sergio. What Lamalo AI
remembers about you, Sergio knows too.

## What you need

- **A Lamalo AI account.** A free account is enough, with 100 credits a month: [create one](https://app.lamalo.ai/signup). Sergio's
  messages use the same credits as your chats on the website.
- **Linux** on a 64-bit Intel or AMD computer, as recent as Ubuntu 24.04 (glibc 2.39 or newer). There is no Windows or
  Mac version yet.
- **Docker**, only if you want Sergio to read or change files on your computer. Everything else works without it.

## Install

Open a terminal, paste this line and press Enter:

```sh
curl -fsSL https://github.com/LamaLo-Reboot/lamalo/releases/latest/download/install-cli.sh | sh
```

The installer checks that your computer can run the program and that the download is intact. Then type:

```sh
lamalo
```

Choose **Sign in with Lamalo AI**, agree in the browser window that opens, and come back to the terminal.

If the terminal answers "command not found", open a new terminal window and try again.

<details>
<summary>Install by hand</summary>

Download `lamalo` and `lamalo.sha256` from the [latest release](https://github.com/LamaLo-Reboot/lamalo/releases/latest)
into the same folder, open a terminal there, then:

```sh
sha256sum -c lamalo.sha256     # must answer: lamalo: OK
chmod +x lamalo
mkdir -p ~/.local/bin && mv lamalo ~/.local/bin/
```

</details>

## Updates

The program updates itself when it starts, and tells you when it did.

## Your files

- Sergio asks before reading a folder, once per folder. You can take that permission back at any time.
- Sergio asks before changing, sending or deleting a file.
- To give Sergio a file yourself, type `@` followed by its path in your message.
- **Lamalo AI saves what Sergio reads**, files on your computer included, in the conversation. Deleting the
  conversation deletes it.

## Languages

English, French, Spanish, German, Italian and Brazilian Portuguese. The program follows the language of your Lamalo AI
profile.

## For developers

With an engine key, run `lamalo --developer`: it asks for the key the first time and opens the engine's tools.

## About this repository

It holds the downloads only: the program, its checksum and the installer, one set per
[release](https://github.com/LamaLo-Reboot/lamalo/releases). The source code is private.

Something wrong? Write to [yacine@lamalo.ai](mailto:yacine@lamalo.ai).
