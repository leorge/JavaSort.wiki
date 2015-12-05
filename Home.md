Welcome to the JavaSort wiki!

This project is based on my another
[project](https://github.com/leorge/qmisort)
in C language.

If you have installed eclipse,
change current directory to your workspace.

    $ cd  <work space>

Download this project.  

    $ git clone https://github.com/leorge/JavaSort
    $ cd JavaSort
If you don't want to installed **git**,
click **<> code** button on the top tab in this page,
and click **Download ZIP** button at the right of the page.
However, I recommend to install git,
because it is easy to update files by the following command.  

    $ git pull

This project needs 2 jar files.

1. [Apache Commons Math 3](https://commons.apache.org/math/download_math.cgi)
to calculate statistics.
1. [Command line parser](http://te-code.sourceforge.net/).

Extract **commons-math3-3.5.jar** from
[commons-math3-3.5-bin.tar.gz](http://www.us.apache.org/dist//commons/math/binaries/commons-math3-3.5-bin.tar.gz)
and **te-common.jar** from
[te-common-3.0.0-pre3.zip](http://sourceforge.net/projects/te-code/files/latest/download?source=files)
to bin/ sub-directory.  

Test

    seq -w 1 10000 | shuf | ./run -T 5 h | C
    QuickHole usec = 4984 spread = 5568 112 % [45546] (35064) 19822 3274 3203 3199 3286 3349 3148 2797 2779
    QuickHole usec = 3193 spread = 252  8 % [2889] 2777 3022 3259 2846 3473 3239 (3483) 3368 3395 3360
    QuickHole usec = 3412 spread = 144  4 % [3403] 3753 3347 3325 3301 3342 3388 (3954) 3359 3364 3531

***
