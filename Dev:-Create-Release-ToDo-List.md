* ### Bump Module Versions
```perl Makefile.PL --set-version x.x.xx```
* ### Update changelog
* ### Commit and push to develop
* ### Create distribution tgz
```bash
git clone https://github.com/sass/perl-libsass
cd perl-libsass
perl Makefile.PL --sassc
perl Makefile.PL --patch
make dist
```
* ### Test compile the tgz
* ### Upload to cpan pause
* ### Create github release


