Welcome to the riverice-cookbook wiki!


<h3>Software dependencies</h3>
<pre>
* MODIS Swath-to-grid Toolbox (ms2gt)
https://nsidc.org/data/modis/ms2gt#obtaining
The software and associated documentation can be downloaded from ftp://sidads.colorado.edu/pub/NSIDC/ms2gt0.5.tar.gz
* hdf4
* hdf5 
* gcc
* IDL or GDL (GNU Data Language)
</pre>
<h3>Manual Software Builds</h3>
<pre>
* install zlib
sudo ./configure --prefix=/usr/local/zlib CFLAGS=-fPIC
sudo make check install

* install hdf5
sudo ./configure --with-zlib=/usr/local/zlib --with-szlib=/usr/local/lib --prefix=/usr/local/hdf --disable-shared CC=/usr/bin/cc
sudo make install

* install netcdf
sudo ./configure --with-hdf5=/usr/local/hdf5/gcc/1.10.2 --with-zlib=/usr/local/zlib --prefix=/usr/local/netcdf/gcc/hdf5-1.10.2/netcdf-4.6.1   
sudo make
sudo make install
</pre>
<h3> ldm configuration on current riverice.gina.alaska.edu </h3>

sudo grep -v ^# /opt/ldm/etc/ldmd.conf
<pre>
EXEC	"pqact"
EXEC	"rtstats -h rtstats.unidata.ucar.edu"

ALLOW	ANY	^((localhost|loopback)|(127\.0\.0\.1\.?$))
ALLOW	ANY	^[a-z].*\.unidata\.ucar\.edu\.?$

ALLOW ANY (10.19.16.*) .* 
ALLOW ANY (137.229.19.*) .* 
</pre>