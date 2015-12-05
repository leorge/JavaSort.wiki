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
If you have not installed **git**,
click **<> code** button on the top tab in this page,
and click **Download ZIP** button.
However, I recommend to install git,
because it is easy to update files by the following command.  

    $ git pull

Download
[Apache Commons Math 3](https://commons.apache.org/proper/commons-math/download_math.cgi)
and extract **commons-math3-3.5.jar** to bin/ sub-directory.  

Download a
[command line parser](http://te-code.sourceforge.net/)
and exptract **te-common.jar** to bin/ sub-directory.  

Test

    $ seq -w 1 1000 | shuf | ./run -T 10 l
    QsortLib usec = 1271 spread = 97 8 % [9814] (1990) 1154 1325 1397 1403 1302 1232 1172 1162 1296