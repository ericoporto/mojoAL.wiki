Welcome to the mojoAL wiki!


## Reminders on how to sync this

Needs having both git and mercurial installed

    sudo apt install mercurial git

Then needs the hg git bridge

    wget https://raw.github.com/felipec/git-remote-hg/master/git-remote-hg -O ~/bin/git-remote-hg
    chmod +x ~/bin/git-remote-hg

Assuming `~/bin/` is on `PATH`.

Then do the syncing with the main branch (`default`)

    git clone git@github.com:ericoporto/mojoAL.git
    cd mojoAL
    git remote add upstream hg::https://hg.icculus.org/icculus/mojoAL/
    git fetch upstream
    git rebase upstream/branches/default
    git push origin default

There may be something wrong above but I will discover eventually.