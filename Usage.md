# Standalone Version

<pre><code>python carpe.py [source] [output] --modules [module_name,...] --advanced_modules [advanced_module_name,...] --cid [case_name] --eid [evidence_name] --sqlite
</code></pre>

Now, We support these modules.
<pre><code>thumbnailcache_connector,searchdb_connector,shellbag_connector,stickynote_connector,windows_timeline_connector,ntfs_connector,eventlog_connector,chromium_connector,filehistory_connector,jumplist_connector,link_connector,esedb_connector,iconcache_connector,recyclebin_connector,registry_connector,prefetch_connector,defa_connector/xls,defa_connector/doc,defa_connector/ppt,defa_connector/hwp,defa_connector/docx,defa_connector/xlsx,defa_connector/pptx,defa_connector/pdf,email_connector</code></pre>

Now, We support these advanced modules.
<pre><code>lv2_os_app_history_analyzer,lv2_os_mft_history_analyzer,lv2_os_log_history_analyzer</code></pre>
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