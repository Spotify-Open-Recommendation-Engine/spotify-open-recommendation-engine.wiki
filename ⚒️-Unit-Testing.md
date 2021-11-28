We're planning to use Python's [built-in unit testing framework](https://docs.python.org/3/library/unittest.html) (`unittest`) for writing and performing tests.

We want to:
- Write unit tests for each of our new scripts.
  - We do *not* need to test Spotipy's functions! We assume they will work as advertised. 
  - Our scripts are like wrappers for Spotipy's functions. We *will* test these, because they are new.

What do we want to test?
- We want to ensure that our scripts return appropriate responses (in acceptable/expected formats) and handle input errors properly.

---
# RUNNING UNIT TESTS

At the moment this is only configured to work on the `backend/test-search` branch. That being said:
- `cd` to the directory root
- `python -m unittest discover tests`
  - This command "discovers" test files within the `tests/` directory and runs them.


---
Scratchpad / reading list
- https://stackoverflow.com/questions/9559963/unit-testing-a-python-app-that-uses-the-requests-library
- https://pypi.org/project/httmock/

CI
- https://docs.github.com/en/actions/automating-builds-and-tests/building-and-testing-nodejs-or-python?langId=py 
- https://stackoverflow.com/questions/58139406/only-run-job-on-specific-branch-with-github-actions
