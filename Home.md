# Build and test some things
```
cd gdal/
make clean
./configure --with-python=`which python3` --with-geos=`which geos-config` --with-proj=/usr/local --prefix=/tmp/foo
make -j8
make install
cd /tmp/foo
export LD_LIBRARY_PATH=/tmp/foo/lib
export PATH=/tmp/foo/bin:$PATH
export PYTHONPATH=/tmp/foo/lib/python3/dist-packages
cd autotest/
python3 -m pytest -v pyscripts/test_gdal2tiles.py::test_gdal2tiles_py_resampling_option

```