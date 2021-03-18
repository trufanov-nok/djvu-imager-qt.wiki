```
bzr dh-make djvu-imager-qt 2.9.b djvu-imager-qt-2.9.b.tar.gz

cd djvu-imager-qt/debian/
rm *.ex *.EX README.* *.docs
cd ..
bzr builddeb --  -us -uc 

bzr builddeb -S
cd ../build-area/

# might require: `pbuilder-dist bionic create` or `pbuilder-dist bionic update`
pbuilder-dist bionic build djvu-imager-qt_2.9.b-0ubuntu1.dsc

dput  ppa:truf/scantailor-universal djvu-imager-qt_2.9.b-0ubuntu1_source.changes
```