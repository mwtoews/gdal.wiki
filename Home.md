# Build and test some things
```
cd gdal
make clean
./configure --with-python=`which python3` --with-geos=`which geos-config` --with-proj=/usr/local --prefix=/tmp/foo
make -j8
make install
cd /tmp/foo
export LD_LIBRARY_PATH=/tmp/foo/lib
export PATH=/tmp/foo/bin:$PATH
export PYTHONPATH=/tmp/foo/lib/python2.7/dist-packages
```