### Download

You can find the latest release either on the [official webpage](http://baudren.github.io/montepython.html) or directly on [Github](https://github.com/baudren/montepython_public). To download them, simply choose the format, zip or tar.gz, and unpack them locally. If you know git, it's even better, you can clone the whole repository.

_It is encouraged to actually use the Github link, as it provides additional information. You can access [all versions](https://github.com/baudren/montepython_public/releases) (since the passage from svn to git), and see their commit message (by clicking on the three dots `...` next to the release number)._

### Prerequisites

Since MontePyhton is a python code, you don't need to compile it or to follow complicated installation steps: just do the few things described in the next section and you are ready to run. However there are prerequistes: having installed a cosmological module to work with (most probably [CLASS](http://class-code.net)), having a correct version of python, and having a few commonly used python modules (scipy, numpy) correctly installed. If this is the case, the steps below will work immediately, otherwise first look at the detailed "Installation Guide" of the MontePython [official documentation](http://monte-python.readthedocs.io).

### Installation

Whichever method you choose to download the code, you can now go to the montepython folder.

~~~ code
]$ cd montepthon
~~~

The only thing you have to change for the code to work is to provide a configuration file. A template is provided with the code, named `default.conf.template`. Simply copy it, and edit it

~~~ code
montepython]$ cp default.conf.template default.conf
montepython]$ favorite-editor default.conf
~~~

and replace the paths in there to match your local configuration. The only one needed by default is the path to the Boltzmann code: `path['cosmo']`. If you have no intention to use the Planck likelihood, then no need to install it, nor to specify its path in `path['clik']`.

_Note that you can have several configuration files in your `montepython/` folder, but that by default, `default.conf` is read. If you want to specify another one, you should run the code with the flag `--conf other.conf`._

To test if the installation succeeded, run

~~~ code
montepython]$ python montepython/MontePython.py -o test -p example.param -N 10
~~~

If there is a problem, look at the detailed "Installation Guide" of the MontePython [official documentation](http://monte-python.readthedocs.io).