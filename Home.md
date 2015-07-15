Welcome to the python-jenkins-template wiki!

Pylint(gist): https://gist.github.com/yangboz/238cbc292f6a611a543e

pylint --rcfile=pylint.cfg -f parseable client/ public/ server/ > pylint.log

UnitTest(nose):

nosetests --with-xunit --with-coverage --cover-inclusive unit_testing/tutorial

CodeCoverage:

python -m coverage xml --include=* 

EPydoc: http://epydoc.sourceforge.net/manual-usage.html

python -m C:\Anaconda\Scripts\epydoc.py --html client -o epydoc --name Title_XYZ || exit 0

SLOCCOUNT:

sloccount --duplicates --wide --details FILE > sloccount.sc

CloneDigger:

C:\Anacoda\Scripts\clonedigger.exe ./directory --output=cpd.xml

PyFlakes:

