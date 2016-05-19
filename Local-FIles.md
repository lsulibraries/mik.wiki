#LSU-Specific notes

##Local Files
Working with CDM via the OCLC webservices is fine, but lengthens the process by adding a considerable amount of request/response operations per collection/item/metadata-file; also adds a dependency on the network, and the availability of the CDM API.

If you have a local copy of the CDM webservices output, point mik at it by setting the FILE_GETTER->local_dir variable in your config.ini and specify the Fetcher class as 'LocalCdmFiles'.

As in this example:

~~~
[FETCHER]
class = LocalCdmFiles
;class = Cdm

...

[FILE_GETTER]
class = CdmSingleFile
local_dir = 'Cached_Cdm_files'
...
~~~