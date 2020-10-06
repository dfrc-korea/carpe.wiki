# Standalone Version

<pre><code>python carpe.py [source] [output] --modules shellbag_connector --cid [case_name] --eid [evidence_name] --sqlite
</code></pre>

## module information
<pre><code>python carpe.py --info
</code></pre>

## help

<pre><code>python carpe.py -h
</code></pre>

## CentOS (Standalone)
Modify conf file:
<pre><code>cd carpe/config
vi carpe.conf
</code></pre>

_carpe.conf_
<pre><code>[paths]
root_storage_path = [path/to/storage]
root_tmp_path = [path/to/temp]
</code></pre>
Set your **root_storage_path** and **root_tmp_path** in _carpe.conf_ file.

## Example use carpe
Command:
<pre><code>$cd carpe/cli
$../venv/bin/python carpe.py /home/user/test.dd /home/user --modules ntfs-connector --cid 1 --eid 1 --sqlite
</code></pre>
Output:
<pre><code>$ls /home/user
1.db
</code></pre>