git init
git branch -M main
git add .
git commit -m 'Initial commit with Profile, Education, Background, Readme, and Test.py'
git checkout -b Fajardo_B1
echo 'Added extra info in Profile.txt'
git add Profile.txt
git commit -m 'Added extra info in Profile.txt'
git checkout main
git checkout -b Fajardo_B2
echo 'Added college info in Education.txt'
git add Education.txt
git commit -m 'Added college info in Education.txt'

git checkout main
git checkout -b Fajardo_B3
echo 'Added contact info in Background.txt'
git add Background.txt
git rm -f Test.py
git commit -m 'Updated Background.txt and removed Test.py'

git checkout main
git checkout -b Fajardo_B4
echo 'Added Git Commands in Readme.txt'
git add Readme.txt
git rm -f Test.py
git commit -m 'Added Git commands in Readme.txt and removed Test.py'

