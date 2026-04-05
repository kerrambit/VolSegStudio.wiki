# Build server as a developer

When developing, it is recommended to use ```uv``` package manager. The following steps then explain how to build the server:

1. Go to the root of the project.
2. Run ```uv init``` to initialise the virtual environment, or run ```uv init --python python3.12``` to specify the Python version (3.12 is currently the version we build the server for).
3. Run ```uv pip install pyinstaller``` to add PyInstaller into the virtual environment.
3. Run ```uv add -r src/server/requirements.txt``` to install all other necessary libraries for the server executable.
4. Run ```source .venv/bin/activate``` to activate the environment.
5. Run ```npm run build:server:uv``` to build the server into ```dist-server``` folder.

If you want to delete the virtual environment and other files created by ```uv```, use ```rm -rf .venv/ uv.lock pyproject.toml```.

---

It is of course possible to build the server also without using any virtual environment, that is what the server building workflow does, see:
```
- name: Setup Python
  uses: actions/setup-python@v5
  with:
     python-version: '3.12'

- name: Install Python dependencies
  run: |
     python -m pip install --upgrade pip
     pip install pyinstaller
     pip install -r src/server/requirements.txt

- name: Build server
  run: npm run build:server
```

This time, the script is not ```build:server:uv```, but just ```build:server```!
