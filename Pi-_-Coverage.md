

- https://coverage.readthedocs.io/en/6.4.4/
- PyCharm code coverage community edition
  - https://stackoverflow.com/questions/57767350/pycharm-coverage-in-community-edition
  - https://intellij-support.jetbrains.com/hc/en-us/community/posts/115000740664-How-to-use-Coverage-py-with-PyCharm-Community-Edition
  - https://geoexamples.com/python/2016/02/15/code-coverage-pylint-pycharm-community.html


```
coverage run --rcfile=c:\_src\project\tests\.coveragerc -m unittest discover -s tests/
coverage report -m
coverage html
"C:\Program Files (x86)\Google\Chrome\Application\chrome.exe" C:\_src\project\htmlcov\index.html

```

# pytest-cov

- https://921kiyo.com/code-coverage-level-with-pytest-cov/
- https://improveandrepeat.com/2021/01/python-friday-53-code-coverage-for-pytest/
- https://improveandrepeat.com/2021/01/python-friday-53-code-coverage-for-pytest/