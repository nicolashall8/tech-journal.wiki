* Create passwordless account: `sudo adduser nicolas --disabled-password`
* Copy and paste the SSH public key file (sec350key.pub) to jump-nicolas. To do this, I used `scp` to copy sec350key.pub from fw01 to jump-nicolas. On jump-nicolas, make sure to copy the key into `/.ssh/authorized_keys` (might need to be root to do so)
* When trying to passwordless SSH from rw01 to jump-nicolas, there can be an `invalid known_hosts` erorr. To get rid of this error, go onto rw01 and rm `.ssh/known_hosts`. Then passwordless SSH should work!
