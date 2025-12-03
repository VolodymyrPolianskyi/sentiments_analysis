python -m venv .venv
source .venv/Scripts/activate

pip install -r requirements.txt

git config --global user.name "VolodymyrPolianskyi"
git config --global user.email "web.vladimir2006@gmail.com"

pip freeze > requirements.txt