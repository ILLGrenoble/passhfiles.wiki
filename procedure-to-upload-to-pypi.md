This page describes the procedure to upload a new version of passhfiles on pypi.

See [here](https://dzone.com/articles/executable-package-pip-install) for a complete tutorial.

- Create a virtual env for building the wheel

      virtualenv ~/venvs/build-passhfiles -p python3
      source ~/venvs/build-passhfiles/bin/activate

- Install prerequesites:

      pip install tqdm
      pip install twine

- Create the file *\~/.pyprc* with the following contents:

      [distutils] 
      index-servers=pypi

      [pypi] 
      repository = https://upload.pypi.org/legacy/ 
      username = ILLGrenoble

- Build the wheel:

      python3 setup.py bdist_wheel

- Upload the wheel:

      python3 -m twine upload dist/passhfiles-x.y.z-py3-none-any.whl

