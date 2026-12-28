# Encrypted static site

Everything in this repository is encrypted with AES-256-GCM (`data.enc` and the files in `m`).
`index.html` is only a loader: it decrypts the content in the browser with the key from the access link.
Without the access link, the files here cannot be read.
