

# Pytest

## Logging

```

```

### Hi-h1


conftest.py
```


#
#
#
from act.actions import ACT_CONFIG, TOP_PROJECT, TOP_TST, TOP_EXP



#
# toolbox
#
import sys
sys.path.insert(0,ACT_CONFIG['tool_dir'])
# from pprint import pprint
# pprint(sys.path)




#
# https://pawamoy.github.io/posts/save-pytest-logs-as-artifact-gitlab-ci/
# https://stackoverflow.com/questions/41400722/pytest-implementing-a-logfile-per-test-method
##################
import pytest
import pathlib
import datetime

@pytest.hookimpl(hookwrapper=True, tryfirst=True)
def pytest_runtest_setup(item):
    
    # organization by splitting the name with underscore
    name_raw = str(item._request.node.name)
    name_list = name_raw.split("_")
    name4cat = name_list[1].lower() if len(name_list) > 1 else "" #category
    name4dir = name_list[2].lower() if len(name_list) > 2 else "" #directory
    name4act = name_list[3].lower() if len(name_list) > 3 else "" #action
    name4tst = "_".join(name_list[4:]) if len(name_list) > 4 else ""
    name4tst = name4tst.lower()

    # full name
    filename=pathlib.Path('..','..','..',TOP_PROJECT+"_",TOP_TST,TOP_EXP,
                          name4cat,name4dir,name4act,name4tst,
                          f"{datetime.datetime.now().strftime('%Y%m%dT_%H%M%S')}.{name_raw}.log"
                          )

    config = item.config
    logging_plugin = config.pluginmanager.get_plugin('logging-plugin')
    logging_plugin.set_log_path(str(filename))
    yield




@pytest.fixture(scope="function")
def my_config(request):
    """
    now is the current time
    pytest test name
    :param request:
    :return:
    """

    # ds1
    my_dict = {'now':f"{datetime.datetime.now().strftime('%Y%m%dT_%H%M%S')}",
               'test_name': str(request.function.__name__)
            }
    my_dict.update(ACT_CONFIG)

    return my_dict

```

### Hi-h2

```

```

### Hi-Logging

```
[pytest]

#
# logging
#
log_cli=true
log_cli_level = CRITICAL
log_cli_format = %(message)s
log_file_level = INFO
log_file_format = %(asctime)s [%(levelname)8s] (%(filename)s:%(lineno)s) %(message)s 
log_file_date_format=%Y-%m-%d %H:%M:%S


#
# [] directories
#
#testpaths = ch3
#testpaths = util
testpaths = tst
#testpaths = t/oracle


#
# [] include files
#
#python_files = util/test_util_my_design.py

#
# [] exclude certain files
#
#addopts = --ignore=b_hw.py
# [] no logging
#addopts = -p no:logging

#
# [] functions
#
#testpaths = a
#python_files = actions.py
#python_functions =  test_*
```


# Coverage

- https://www.youtube.com/watch?v=0Bniecq_E0I

## Snippet

- .coveragerc

```
[run]
source
```

```
coverage run -m pytest
coverage report -m 
coverage html
```


### Sphinx Documentation

