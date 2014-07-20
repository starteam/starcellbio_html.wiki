pip install -r requirements.txt (found in starcellbio_html folder)

copy to virtual environment

install pip, virtualenv, and virtualwrapper

to start the server run:

./manage.py runserver


mysql may not work at first due to some error, to fix this error, issue the following command and it should be fixed

launchctl load -w /usr/local/Cellar/mysql/5.6.13/homebrew.mxcl.mysql.plist

(may be some variation with number following /mysql/)