# Prestium

Prestium is a Linux OS that natively runs I2P. It's a live disk.  
I (Doingfedtime) am NOT the creator of this. 
The creator said on Reddit that he would not make a repo for this. From what I saw, it was too good not to share this way. 

The torrent file is made by me. The download off the creators website is slow and took me forever. 
This torrent file is hosted on a seedbox, so there should be NO issues with speed when downloading it. 

Please, seed. I will not be paying for the seedbox for a second month! 

The creator's handle is Opicaak (Reddit: u/Opicaak); his other contacts are in contact-me.txt.

The subreddit for this distro is r/prestium.

## Verify the download

`hash.txt` is signed by the creator (`public_key.asc`, fingerprint 44BE 6FDE 70FF 2362 4443 82A2 875D 63BD 034D 7CF7):

    gpg --import public_key.asc
    gpg --verify hash.txt
    sha256sum Prestium-1.2.1-amd64.iso

Compare the result with the SHA256 line for `Prestium-1.2.1-amd64.iso` in `hash.txt`. The key has expired, so gpg prints an expiry warning next to "Good signature". `hash.txt` also lists the EE ISO and `Prestium-FS.tar.xz`, which are on the creator's site and not in this repository or torrent. `mirrors.txt` lists the creator's site addresses.

## License

The Prestium files are under the BSD-3-Clause license, Copyright (c) 2022-2023 Project Prestium. See [LICENSE](LICENSE).
