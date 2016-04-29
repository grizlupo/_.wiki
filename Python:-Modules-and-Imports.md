이 글은 [Modules and Imports](https://pymotw.com/3/sys/imports.html)를 따라해 보면서
배우게 된 내용을 요약하려는 의도록 작성된 것이다.

# Imported Modules

파이썬이 import한 모든 모듈은 sys.modules에 있다. 모듈의 이름으로 모듈의 객체를 넣을 수 있는 사전이다.

# Built-in Modules

따로 배포하지 않아도 되는 자체에 포함된 모듈들이 있다. sys.builtin_module_names은 그런 모듈들의 목록이다. 
독립된 파일로 분리되어 있지 않은 것이고, 이것들도 사용할 때는 import 과정을 거쳐야 한다.

# Import Path

sys.path는 파이썬이 모듈을 찾는 디렉토리의 목록이다. 파이썬은 이 목록에 있는 디렉토리에서만 모듈을 찾는다.
PYTHONPATH 환경변수에 지정된 디렉토리도 여기에 반영된다.
append나 insert로 디렉토리를 추가하면 이후의 import에 바로 반영이 된다.

관련해서 재밌는 예제가 포함되어 있다.

```{python}
    # sys_path_modify.py
    import imp
    import os
    import sys

    base_dir = os.path.dirname(__file__) or '.'
    print('Base directory:', base_dir)

    # Insert the package_dir_a directory at the front of the path.
    package_dir_a = os.path.join(base_dir, 'package_dir_a')
    sys.path.insert(0, package_dir_a)

    # Import the example module
    import example
    print('Imported example from:', example.__file__)
    print('\t', example.DATA)

    # Make package_dir_b the first directory in the search path
    package_dir_b = os.path.join(base_dir, 'package_dir_b')
    sys.path.insert(0, package_dir_b)

    # Reload the module to get the other version
    imp.reload(example)
    print('Reloaded example from:', example.__file__)
    print('\t', example.DATA)
```

결과는 아래와 같다.

```
    $ python3 sys_path_modify.py

    Base directory: .
    Imported example from: ./package_dir_a/example.py
             This is example A
    Reloaded example from: ./package_dir_b/example.py
             This is example B        
```

같은 이름의 모듈을 import하지만 검색 경로가 달라지면서 전혀 다른 파일을 import하고 있는 모습니다.

# Custom Importers

경로를 바꿔주는 방법만으로도 파이썬의 import 과정에 끼어들 수 있지만,
좀 더 적극적인 방법들도 있다.

sys.path_hooks과 관련해서 이런 예시가 제시되어 있다.

```{python}
    # sys_path_hooks_noisy.py
    import sys

    
    class NoisyImportFinder:

        PATH_TRIGGER = 'NoisyImportFinder_PATH_TRIGGER'

        def __init__(self, path_entry):
            print('Checking {}:'.format(path_entry), end=' ')
            if path_entry != self.PATH_TRIGGER:
                print('wrong finder')
                raise ImportError()
            else:
                print('works')
            return

        def find_module(self, fullname, path=None):
            print('Looking for {!r}'.format(fullname))
            return None


    sys.path_hooks.append(NoisyImportFinder)

    for hook in sys.path_hooks:
        print('Path hook: {}'.format(hook))

    sys.path.insert(0, NoisyImportFinder.PATH_TRIGGER)

    try:
        print('importing target_module')
        import target_module
    except Exception as e:
        print('Import failed:', e)
```

결과는

```
    $ python3 sys_path_hooks_noisy.py

    Path hook: <class 'zipimport.zipimporter'>
    Path hook: <function FileFinder.path_hook.<locals>.path_hook_for_FileFinder at 0x100734950>
    Path hook: <class '__main__.NoisyImportFinder'>
    importing target_module
    Checking NoisyImportFinder_PATH_TRIGGER: works
    Looking for 'target_module'
    Import failed: No module named 'target_module'
```

# Importing from a Shelve

