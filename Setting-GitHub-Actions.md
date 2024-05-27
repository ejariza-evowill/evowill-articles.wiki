Github actions is a CI/CD tool that is integrated with Github. It allows you to automate your workflow. You can use it to build, test, and deploy your code. In this article, we will learn how to set up Github actions for your pet project.

## Checking for style and syntax errors

### Step 1: Adding flake8 for linting
First, we need to add flake8 to our project. Flake8 is a tool that checks your code for style and syntax errors. To add flake8, you need to install it using pip:

```bash
pip install flake8
```

Don't forget to add flake8 to your `requirements.txt` file.

#### Adding required files
Before proceeding, create a new branch (from develop) just like with all other tasks/features.

Next, create a `.flake8` file in the root of your project with the following content:

```ini
[flake8]
max-line-length = 100
ignore = W503
exclude = .git,__pycache__,venv,blog/migrations
```

This configuration sets the maximum line length to 100 characters, ignores the [`W503` error](https://www.flake8rules.com/rules/W503.html), and excludes the `.git`, `__pycache__`, and `venv` directories from linting.

Now you can run flake8 on your code to check for style and syntax errors:

```bash
flake8 . 
```

make sure to run this command from the root of your project, where the `.flake8` file is located, also make sure that you exclude migrations directories from linting, using the right relative path.


#### Understanding the errors
Style errors may look like this:

```bash
./app.py:10:1: F401 'os' imported but unused
```

This error indicates that in the line 10 of the `app.py` file, the `os` module is imported but not used. You can fix this error by removing the unused import. F401 is the error code for this specific issue, and you can look it up in the [flake8 documentation](https://flake8.pycqa.org/en/latest/user/error-codes.html) for more information.

#### Fix errors using autopep8
You can use the `autopep8` tool to automatically fix some of the errors reported by flake8. To install `autopep8`, run:

```bash
pip install autopep8
```

To fix the errors, run:

```bash
autopep8 --in-place --aggressive --aggressive path/to/file.py
```

learn more about autopep8 [here](https://pypi.org/project/autopep8/).

Even after running autopep8, it is possible that some errors cannot be fixed automatically. In that case, you need to fix them manually.

Make sure that you fix all errors before pushing the changes to your repository.


### Step 2: Setting up Github actions for style
To set up Github actions, create a `.github/workflows` directory in the root of your project. Inside this directory, create a `main.yml` file with the following content:

```yaml
name: Python style check

on: [push, pull_request]

jobs:
  style:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v2

    - name: Set up Python 3.8
      uses: actions/setup-python@v2
      with:
        python-version: 3.x

    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install flake8

    - name: Run flake8
      run: flake8 .
      working-directory: ROOT_DIR
      continue-on-error: false
```

This configuration sets up a Github action that runs flake8 on your code whenever you push or create a pull request. It uses the `actions/checkout@v2` action to check out your code, the `actions/setup-python@v2` action to set up Python 3.8, and the `flake8` command to run the linter.

Make sure that the `working-directory` is set to the correct directory where your code is located and where your .flake8 file is located. and that you exclude migrations directories from linting, using the right relative path.

### Step 3: Pushing the changes
After adding the required files, push the changes to your repository and create a pull request. Once the pull request is created, Github actions will run flake8 on your code and report any errors.

[[/images/setting-github-actions/github-checks.png|Setting up Github actions]]

### Step 4: Fixing the errors

If there are any errors reported by flake8, you need to fix them before merging the pull request. You can see the errors in the Github actions tab of your pull request.

[[/images/setting-github-actions/github-actions-errors.png|Github actions errors]]

Once you have fixed all the errors, push the changes to your branch and the Github actions will run again. If there are no errors, the pull request checks should look like this:

[[/images/setting-github-actions/github-actions-success.png|Github actions success]]

## Checking for test passing

### Step 1: Adding a new workflow for tests
To check if your tests are passing, you need to add a new workflow to your Github actions configuration. Create a new file called `tests.yml` in the `.github/workflows` directory with the following content:

```yaml
name: Django CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest

    services:
      db:
        image: postgres:12
        env:
          POSTGRES_USER: postgres
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: github_actions
        ports: ['5432:5432']
        options: --health-cmd pg_isready --health-interval 10s --health-timeout 5s --health-retries 5

    steps:
    - uses: actions/checkout@v2

    - name: Set up Python 3.8
      uses: actions/setup-python@v2
      with:
        python-version: 3.x

    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install -r requirements.txt

    - name: Run tests
      run: |
        pytest .
      env:
        DJANGO_SETTINGS_MODULE: myblog.settings
        DATABASE_URL: postgres://postgres:postgres@localhost:5432/github_actions
        DB_USER: postgres
        DB_PASSWORD: postgres
        DB_NAME: github_actions
```

This configuration sets up a Github action that runs your tests whenever you push or create a pull request. It uses the `actions/checkout@v2` action to check out your code, the `actions/setup-python@v2` action to set up Python 3.8, and the `pytest` command to run your tests.

Make sure that your settings get the correct environment variables, you can achieve that by using the `os` module in your `settings.py` file, for example:

```python
import os
...
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': os.environ.get('DB_NAME','my_db'),
        ...
        }
}
```

Once you have set up the tasks correctly, your Pull Request checks should look like this:

[[/images/setting-github-actions/github-actions-tests.png|Github actions tests]]

Details of tests task should look like this:

[[/images/setting-github-actions/github-actions-tests-details.png|Github actions tests details]]

Make sure that test ran in your CI/CD.

## Adding Coverage to your tests
To add coverage to your tests, you need to install the `coverage` package. You can do this by modifying your tests workflow file:

```yaml
name: Django CI

...

    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install -r requirements.txt
        pip install coverage

    - name: Run tests with coverage
      run: |
        coverage run --source=myblog/ -m pytest .
        coverage report
...
```

After running the tests with coverage, you can see the coverage report in the Github actions tab of your pull request:

[[/images/setting-github-actions/github-actions-coverage.png|Github actions coverage]]
 
