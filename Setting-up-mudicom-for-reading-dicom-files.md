I found that setting up mudicom to be very, very complicated. Hopefully this guide can help out!

_Note_: This setup is just for Mac OS X. I have not set it up in other Operating Systems yet.

## 1. Install Dependencies

### Python 2.7 

This should be simple enough if you are using OS X's built in Python 2.7. However, most of us have Homebrew, so we actually have _two_ versions of Python 2.7 running on our system. This can cause issues later when attempting to perform the `import mudicom` line, so a workaround is the following (credit to [this website](http://vinllen.com/switch-python-version-and-solve-this-problemfatal-python-error-pythreadstate_get-no-current-thread/) for the clear explanation:

1. Delete old python version by OS-X: 
```
sudo mv /System/Library/Frameworks/Python.framework/Versions/2.7 /System/Library/Frameworks/Python.framework/Versions/2.7_backup
```
_Note_: if you receive error `Operation not Permitted`, it is likely that your Mac's System Integrity Protection is on, so you'll need to reboot your computer, press ⌘+R during bootup, and open Terminal from `Utilities > Terminal`. Then, run the following in Terminal:
```
csrutil disable
reboot 
```
2. Move the new python: 
```
sudo mv /usr/local/Cellar/python/2.7.11/Frameworks/Python.framework/Versions/2.7 /System/Library/Frameworks/Python.framework/Versions/2.7
```
3. Setting group to wheel if needed: 
```
sudo chown -R root:wheel /System/Library/Frameworks/Python.framework/Versions/2.7
```
4. Updating the current link if needed: 
```
sudo rm /System/Library/Frameworks/Python.framework/Versions/Current
sudo ln -s /System/Library/Frameworks/Python.framework/Versions/2.7 /System/Library/Frameworks/Python.framework/Versions/Current
```

### dicom3tools

1. Download `http://www.dclunie.com/dicom3tools/workinprogress/macexe/`
2. Unzip
3. Move `dciodvfy` to `/usr/local/bin/`

### [numpy](http://www.numpy.org/), [PIL](https://github.com/python-pillow/Pillow), [Matplotlib](http://matplotlib.org/)

These are pretty straightforward. Just follow their website's instructions to install. Most can be done with `pip`.

### GDCM (DUH DUH DUH!)

Okay this is the hardest library to install. Here are the steps:

1. Install [CMAKE](https://cmake.org/download/)
2. Install SWIG
```
$ wget http://prdownloads.sourceforge.net/swig/swig-3.0.2.tar.gz
$ tar -zxvf swig-3.0.2.tar.gz
$ cd swig-3.0.2
$ ./configure
$ make
$ make install
```
3. Install GDCM
Make sure to download the latest [GDCM version](https://sourceforge.net/projects/gdcm/files/gdcm%202.x/). Untar it by running `tar -zxvf gdcm-<insert your version>.tar.gz`.

From here on, follow pretty much the guide on mudicom's README. You'll want a separate build folder. So above your gdcm folder:
```
$ mkdir gdcm-build
$ cd gdcm
$ rm CMakeCache.txt
$ cd ../gdcm-build
$ cmake ../gdcm-<insert your version> -DCMAKE_C_FLAGS=-fPIC -DCMAKE_CXX_FLAGS=-fPIC -DGDCM_WRAP_PYTHON=ON
```

Next, make sure that you have `llvm` installed.
```
$ brew install llvm --with-clang -stdlib=libc++
```

Lastly:
```
$ make
$ sudo make install
```

_Note_: If you run into issues related to XML documents being empty while running `make`, make sure your WiFi connection is encrypted; open WiFi without username and password result in the XML error. If you have to connect to open WiFi, set up a VPN on your machine, and that will bypass any make errors.

## 2. mudicom Usage

```python
import mudicom
mu = mudicom.load("mudicom/tests/dicoms/ex1.dcm")

# creates image object
img = mu.image
# creates numpy object from image object
img_np = img.numpy

# using Pillow, saves DICOM image
img.save_as_pil("ex1.jpg")
# using matplotlib, saves DICOM image
img.save_as_plt("ex1_2.jpg")
```