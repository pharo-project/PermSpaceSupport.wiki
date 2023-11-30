For using the perm space two steps are needed. 
1) Convert the image to the new composed format.
2) Execute the image with the new VM.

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

```smalltalk
Metacello new
	baseline: 'PermSpaceSupport';
	repository: 'github://pharo-project/PermSpaceSupport:v1.0.0';
	onConflictUseIncoming;
	load.
```
## Migrating Classes, Methods and Literals

Then execute the expression to migrate the objects:

```smalltalk
aPermSpace := PermSpaceInBulk  new.

RPackageOrganizer default packages
	do: [ :e | e moveContentToPermSpace: aPermSpace ].
aPermSpace flush
```

And save the image, the saved image will have saved the objects in the permanent Space.

## Migrating All Old Spaces to Perm Space

Then execute the expression to migrate all objects:

```smalltalk
PermSpace new moveToPermSpaceAllOldObjects
```

And save the image, the saved image will have saved the objects in the permanent Space.
 
Already built artifacts
=======================

The conversion image is already generated in [https://ci.inria.fr/pharo-ci-jenkins2/job/pharo-vm/view/change-requests/job/PR-488/52/artifact/VMMaker-Image.zip](https://ci.inria.fr/pharo-ci-jenkins2/job/pharo-vm/view/change-requests/job/PR-488/52/artifact/VMMaker-Image.zip)

The VMs can be accessed here: 

[https://ci.inria.fr/pharo-ci-jenkins2/job/pharo-vm/view/change-requests/job/PR-488/52/artifact/](https://ci.inria.fr/pharo-ci-jenkins2/job/pharo-vm/view/change-requests/job/PR-488/52/artifact/)

