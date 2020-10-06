
# Introduction


# CentOS
## Git
To retrieve the source from the repository make sure to install: git

On a Redhat-based system it can be installed by running:
<pre><code>yum install git
</code></pre>

## Installed
To build carpe using the RedHat package tools make sure you have the following packages installed:
<pre><code>yum install python python-devel
yum groupinstall "Development Tools"
</code></pre>

## Install Carpe
Git clone:
<pre><code>git clone https://github.com/dfrc-korea/carpe.git
</code></pre>

Modify build.sh: change **python** -m venv ./venv to **python3** -m venv ./venv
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

## Git
On Windows download git from: http://git-scm.com/download/win

To get the source Using git run:
<pre><code>git clone https://github.com/dfrc-korea/carpe.git</code></pre>

## Install Carpe

Installing the Requirements Library to Run Carpe in PowerShell:
<pre><code>.\carpe\build.ps1</code></pre>

Change Powershell Execution Policy to Run Carpe:
<pre><code>Set-ExecutionPolicy Unrestricted -> "A"</code></pre>

## Run Carpe
<pre><code>Python .\cli\carpe.py [Input File Path(Source)] [Output Path(Output)] 
[--module option] [--advanced modules option] [--Case Id] 
[--Evidence Id] [--DB option]
</code></pre>