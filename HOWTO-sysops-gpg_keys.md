# HOWTO: GPG / GPG2 authentication & key protected files

GPG keys, similarly to SSH keys, allows the certification of Identity by being linked to a user e-mail.
Furthermore, these keys can be used by command line tools like `gpg2` to compress and protect sensible data behind
either a passphrase or a key ring.

This HOW-TO deals with:

- Creating GPG ID keys;
- Associate to GPG keys or edit user information and e-mails;
- Create and encrypt password/passphrase or key-protected compressed files;
- Open and decrypt the above files.



### References:

- [Generating a new GPG key](https://help.github.com/articles/generating-a-new-gpg-key/)
- [Associating an email with a GPG key](https://help.github.com/articles/associating-an-email-with-your-gpg-key/)
- [Adding GPG key to your GitHub account](https://help.github.com/articles/adding-a-new-gpg-key-to-your-github-account/)
- [Telling GIT about your GPG key](https://help.github.com/articles/telling-git-about-your-gpg-key/)
- [Signing commits using GPG](https://help.github.com/articles/signing-commits-using-gpg/)
- [Encrypting & decrypting files with a password](https://www.cyberciti.biz/tips/linux-how-to-encrypt-and-decrypt-files-with-a-password.html)
- [Removing interaction with TTY for password-protected GPG-encrypted files](https://unix.stackexchange.com/questions/60213/gpg-asks-for-password-even-with-passphrase)



## Create a GPG2/PGP ID key:

Assuming gpg2 is installed:

```bash
  $> gpg --gen-key
```

(Alternatively, if the above doesn't work, try with a: `gpg --default-new-key-algo rsa4096 --gen-key`)

Specify the kind of key (RSA & RSA), with a key size of 4096; select an expiration-less key.
Verify the correcteness of the choices, type your user information (user name, comment and email) and a very long passphrase,
containing at least 1 non-standard character.

Keep in mind that the key itself should be linked to the same e-mails used to commit to GitHub for ease of configuration.


Use `gpg --list-secret-keys --keyid-format LONG` to enlist the defined keys.

From the list of GPG keys, copy the GPG key ID you'd like to use. In the following example, the GPG key ID is `3AA5C34371567BD2`:

```bash
  $> gpg --list-secret-keys --keyid-format LONG

  /Users/hubot/.gnupg/secring.gpg
  ------------------------------------
  sec   4096R/3AA5C34371567BD2 2016-03-10 [expires: 2017-03-10]
  uid                          Hubot 
  ssb   4096R/42B317FD4BA89E7A 2016-03-10
```

Use the GPG ID to show the ASCII public GPG key:

```bash
  $> gpg --armor --export <YOUR_GPG_KEY_ID>
```

Copy your GPG key, beginning with `-----BEGIN PGP PUBLIC KEY BLOCK-----` and ending with `-----END PGP PUBLIC KEY BLOCK-----`.
This plain text is the one that has to be added to your GitHub account, [like this](https://help.github.com/articles/adding-a-new-gpg-key-to-your-github-account/).

To create a public key file use: `gpg --export -a "YOUR_USER_NAME" > gpg_public.key`



## Edit/add GPG key ID user information:

As above, extract & copy the Key ID from the stored keys to be used for selecting the correct key to be edited:

```bash
  $> gpg --list-secret-keys --keyid-format LONG
```

To add another user ID/email to the same key, use:

```bash
  $> gpg --edit-key <YOUR_GPG_KEY_ID>
  gpg> adduid
```

Edit user information following the prompts, then confirm the update & re-type the passphrase.
At the end, exit the GPG shell with saving:

```gpg
  gpg> save
```

As above, print-out the update public key with:

```bash
  $> gpg --armor --export <YOUR_GPG_KEY_ID>
```



## Create+Encrypt password/passphrase protected files:

Although it's possible (and advised) to encrypt using a personal GPG key, in order for the file to be shared and used by others that do not have your public key yet, it easier (although less secure) to use a symmetric encoding (`-c`) with a simple password or passphrase, unrelated to the passphrase used for the keychain or your personal GPG key.

Create, for example, a shareable MySQL encrypted dump:

```bash
  $> mysqldump --host=localhost -u root --password="<MYSQL_PASSWORD>" -l --triggers --routines -i --skip-extended-insert --no-autocommit --single-transaction goggles_test | gpg -c --batch --passphrase "<ANY_STRING_PASSPHRASE>" > test_enc_dump.gpg
```



## Open+Decrypt password/passphrase protected files:

Expand & decrypt a MySQL encrypted dump:

```bash
  $> gpg -d --passphrase "<ANY_STRING_PASSPHRASE>" test_enc_dump.gpg > decoded_dump.sql
```
