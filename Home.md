http://hg-git.github.io/

    hg clone https://bitbucket.org/pypa/pypi
    mkdir pypi-git
    cd pypi-git
    git init --bare
    cd ../pypi
    hg push ../pypi-git
    cd ../pypi-git
    git push -u ssh://git@github.com/pydotorg/pypi master

https://bitbucket.org/durin42/hg-git/issue/93/pushing-to-empty-repository-on-github#comment-15690976
