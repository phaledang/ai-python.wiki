# 1. Install uv
curl -LsSf https://astral.sh/uv/install.sh | sh

# 2. Reload your shell
source ~/.bashrc

# 3. Verify uv
uv --version

# 4. Go to your project
cd api

# 5. Delete old virtual environment if it exists
rm -rf .venv

# 6. Create a new Python 3.11 virtual environment
uv venv --python 3.11 .venv

# 7. Activate it
source .venv/bin/activate

# 8. Verify Python
python --version

# 9. Verify which Python is active
which python
# 10 Install requirement file

uv pip install -r requirements.txt

uv pip install -r requirements.dev.txt

# 10.  Deactivate current virtual environment
deactivate

# 11. Delete the old environment
rm -rf .venv

# 12. Verify it was removed
ls -la