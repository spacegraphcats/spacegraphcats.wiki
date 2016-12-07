## Travis

https://travis-ci.org/ is a continuous integration system. What it means is that it runs our tests automatically on a server. The instructions for travis are in [.travis.yml](https://github.com/spacegraphcats/spacegraphcats/blob/master/.travis.yml) and you can track the runs at https://travis-ci.org/spacegraphcats/spacegraphcats

The great thing about it is that we know that tests are still passing and we will never forget running the tests before merging a pull request. It is not a replacement for local testing but a safety net. 

## How to run tests

If you installed all requirements (`pip install -r requirements.txt`), you installed a test runner. 

TO run the tests, execute the following command in the root directory

```bash
py.test
```

If everything is fine, you will see

```
================================ test session starts =================================
platform darwin -- Python 3.5.2, pytest-3.0.3, py-1.4.31, pluggy-0.4.0
rootdir: /Users/domoritz/Developer/git/spacegraphcats, inifile: pytest.ini
collected 16 items

spacegraphcats/test_cmd_line.py ..............
spacegraphcats/test_graph.py .
spacegraphcats/test_parser.py .

============================= 16 passed in 12.82 seconds =============================
```

If there is a test failure, you will see something like

```
================================ test session starts =================================
platform darwin -- Python 3.5.2, pytest-3.0.3, py-1.4.31, pluggy-0.4.0
rootdir: /Users/domoritz/Developer/git/spacegraphcats, inifile: pytest.ini
collected 16 items

spacegraphcats/test_cmd_line.py ..............
spacegraphcats/test_graph.py .
spacegraphcats/test_parser.py F

====================================== FAILURES ======================================
______________________________ ParserTest.test_parsing _______________________________

self = <spacegraphcats.test_parser.ParserTest testMethod=test_parsing>

    def test_parsing(self):
        all_ids = []
        all_sizes = []
        all_names_v = []
        all_values_v = []

        def collect_vertex(id, size, names, values):
            all_ids.append(id)
            all_sizes.append(size)
            all_names_v.append(names)
            all_values_v.append(values)

        all_srcs = []
        all_dests = []
        all_names_e = []
        all_values_e = []

        def collect_edge(src, dest, names, values):
            all_srcs.append(src)
            all_dests.append(dest)
            all_names_e.append(names)
            all_values_e.append(values)

        with open(os.path.join(DIR, 'parser-examples/graph.gxt')) as f:
            self.p = parser.parse(f, collect_vertex, collect_edge)

>       self.assertEqual(all_ids, [1, 2, 4])
E       AssertionError: Lists differ: [1, 2, 3] != [1, 2, 4]
E
E       First differing element 2:
E       3
E       4
E
E       - [1, 2, 3]
E       ?        ^
E
E       + [1, 2, 4]
E       ?        ^

spacegraphcats/test_parser.py:38: AssertionError
======================== 1 failed, 15 passed in 12.59 seconds ========================
```

`py.test --help` shows you what optional arguments you can provide to e.g. only run a particular test so the test run faster or change the output. 

## How to add a new test

We should test external behavior. Think about how another class will invoke methods on your class and what arguments it will provide. A good API is easy to understand and requires only a few arguments. Many arguments is a sign of too much coupling. 

To add a new test for your file, create a new file with the `test_` prefix. So if you want to test `graph.py`, create a file `test_graph.py`. Let's say you want to test a great method that takes a string description of the graph and returns a graph.

Then use this template for the file and add your own tests. 

```python
import unittest

import spacegraphcats.graph as graph

class GraphTest(unittest.TestCase):
    def test_create_simple_line(self):
        desc = 'a->b, c->d, b->c'
        
        expected = {'a': 'b', 'c': 'd', 'b': 'c'}
        actual = graph.create(desc)
 
        self.assertEqual(actual, expected)
```

The first line imports the testing framework. We then create a test case class `GraphTest`, which inherits `unittest.TestCase` (we could have more test case classes in the same file). Inside this class, we can have an arbitrary number of test methods (starting with `test_`). As a guideline, I would try to use classes to group related tests but if tests are testing very different aspects, use a separate test case class. 

As soon as you add a few tests, you can run `py.test` to see whether your code satisfies your tests. 
