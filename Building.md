# Supported OS
- [CentOS](#CentOS)
- [Windows](#Windows)

# CentOS
## Git
To retrieve the source from the repository make sure to install: git

On a Redhat-based system it can be installed by running:
<pre><code>yum install git
</code></pre>

## Installed
To build carpe using the RedHat package tools make sure you have the following packages installed:
* **Python 3.7.x** is required.
* **Python 3.7.x** must be registered in the system environment variable.
<pre><code>yum install python python-devel
yum groupinstall "Development Tools"
</code></pre>

## Install Carpe
Git clone:
<pre><code>git clone https://github.com/dfrc-korea/carpe.git
</code></pre>

Modify build.sh:
* Change _**python** -m venv ./venv_ to _**python3** -m venv ./venv_
<pre><code>cd carpe
vi build.sh
</code></pre>

To build carpe:
<pre><code>./build.sh
</code></pre>

To confirm use following commands to carpe installation correctly:
<pre><code>cd carpe/cli
../venv/bin/python carpe.py --info
</code></pre>
# Windows

## Python
To build CARPE, The Python 3.7.x is required.

The Python 3.7.x must be registered in the system environment variable.

## Git
On Windows download git from: http://git-scm.com/download/win

To get the source Using git run:
<pre><code>git clone https://github.com/dfrc-korea/carpe.git</code></pre>

## Visual Studio Community 2019
Download from: https://visualstudio.microsoft.com/ko/vs/features/cplusplus/

And, install "Desktop development with C++"

## Install Carpe

To run Carpe, We must change Powershell Execution Policy.

Execute Powershell as administrator:
<pre><code>Set-ExecutionPolicy Unrestricted</code></pre>

And enter
<pre><code>A</code></pre>


Installing the Requirements Library to Run Carpe in PowerShell:
<pre><code>.\build.ps1</code></pre>