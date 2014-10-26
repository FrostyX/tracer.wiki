**Documentation was moved to** <http://docs.tracer-package.com/en/latest/>

## Tracer [<img src="https://coveralls.io/repos/FrostyX/tracer/badge.png?branch=master" alt="Coverage Status" align="right">](https://coveralls.io/r/FrostyX/tracer?branch=master)[<img src="https://travis-ci.org/FrostyX/tracer.svg?branch=master" alt="Travis" align="right">](https://travis-ci.org/FrostyX/tracer)

Tracer finds outdated running applications in your system

Tracer determines which applications use outdated files and prints them. For special kind of applications such as services or daemons, it suggests a standard command to restart it. Detecting whether file is outdated or not is based on a simple algorithm. If application has loaded in memory any version of a file which is provided by any package updated since system was booted up, tracer consider this application as outdated.

## Wiki
- [User Guide](http://docs.tracer-package.com/en/latest/user-guide/)
- [Developer Guide](http://docs.tracer-package.com/en/latest/developer-guide/)
- [Get Tracer](http://docs.tracer-package.com/en/latest/get-tracer/)

## Feedback
Please report any bugs or feature requests to [issues](https://github.com/FrostyX/tracer/issues) on this repository. Pull requests are also welcome, but please visit [Developer Guide](https://github.com/FrostyX/tracer/wiki/Developer-Guide) first. If you rather want a talk or something, you can find me on `#gentoo.cs` or `#fedora-cs` `@freenode` or you can [mail me](mailto:frostyx@email.cz).