Welcome to the python-jenkins-template wiki!

Pylint(gist): https://gist.github.com/yangboz/238cbc292f6a611a543e

pylint --rcfile=pylint.cfg -f parseable client/ public/ server/ > pylint.log

UnitTest(nose): http://pythontesting.net/framework/nose/nose-introduction/

nosetests --with-xunit --with-coverage --cover-inclusive unit_testing/tutorial

CodeCoverage: https://docs.python.org/devguide/coverage.html

python -m coverage xml --include=* 

EPydoc: http://epydoc.sourceforge.net/manual-usage.html

python -m C:\Anaconda\Scripts\epydoc.py --html client -o epydoc --name Title_XYZ || exit 0

SLOCCOUNT: http://www.dwheeler.com/sloccount/

sloccount --duplicates --wide --details FILE > sloccount.sc

CloneDigger: http://clonedigger.sourceforge.net/

C:\Anacoda\Scripts\clonedigger.exe ./dir --output=cpd.xml

PyFlakes: https://pypi.python.org/pypi/pyflakes

pyflakes ./dir >pyflakes.report
