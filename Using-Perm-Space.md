Clonning the repository
-----------------------

```
 git clone  https://github.com/pharo-project/pharo-vm
 git checkout feat/permSpace
```

Generating the last image for converting 
----------------------------------------

To generate the image, and to compile the VM it is better to do it out-of-source directory.
We need to create a new directory, and do the build in that directory.

``` 
 cmake ../git-repos/pharo-vm/ -B . -DPHARO_DEPENDENCIES_PREFER_DOWNLOAD_BINARIES=TRUE -DIMAGE_FORMAT=ComposedFormat
 make vmmaker
``` 
 
Building the VM
---------------

```
 make install 
```

This build generate the VM in build/dist
  
 
Converting an image
-------------------

Taking the image generated in build/vmmaker we can generate the new format image with the following expression:

```smalltalk
VMSpurImageToComposedImageMigrationProcess new
    migrate: 'C:\cygwin64\home\pablo\dev\Pharo\ECLIPS~1\img\Pharo.image' to: 'C:\cygwin64\home\pablo\dev\Pharo\ECLIPS~1\img\New.image' 
```

Migrating objects to PermSpace
------------------------------

To migrate objects to permSpace is need to load the following baseline:

```
Metacello new
	baseline: 'PermSpaceSupport';
	repository: 'github://tesonep/PermSpaceSupport:main';
	load
```

