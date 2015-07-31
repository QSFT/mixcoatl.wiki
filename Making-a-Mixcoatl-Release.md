
    git checkout develop
    git branch release/1.1.0
    vim REASENOTES.md
    vim mixcoatl/__init__.py (bump version)
    git commit -a
    git push upstream release/1.1.0

make PR and review

    git checkout master
    git merge --no-ff release/1.1.0
    git push upstream master
    git tag -a 1.1.0
    git push upstream master --tags

test before going to pypi (could also do this before tag):

    python setup.py sdist upload -r https://testpypi.python.org/pypi
    # go make yourself a virtualenv
    pip install --extra-index-url https://pypi.python.org/simple -i https://testpypi.python.org/pypi  mixcoatl

now for real:

    python setup.py sdist upload -r https://pypi.python.org/pypi
