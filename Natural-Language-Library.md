# Natural Language Library

Welcome to the NLL wiki!

Natural language Library ହେଉଛି ଏକ Python ଲାଇବ୍ରେରୀ ଯାହା ଲୋକଙ୍କୁ ମାତୃଭାଷାରେ ପାଇଥନ୍ ସହିତ କୋଡ୍ କରିବାରେ ସାହାଯ୍ୟ କରେ | ସାଧାରଣ ଲୋକଙ୍କ ଉନ୍ନତି ପାଇଁ ଏହି ପ୍ରକଳ୍ପର ମୂଳ ଲକ୍ଷ୍ୟ | ଆମର ଲକ୍ଷ୍ୟ ହେଉଛି ଆଞ୍ଚଳିକ ଭାଷାରେ ଏକ ପାଇଥନ୍ ଲାଇବ୍ରେରୀ ସୃଷ୍ଟି କରିବା | ବିଭିନ୍ନ ସ୍ଥାନ ଏବଂ ବିଭିନ୍ନ ଭାଷାର ଲୋକମାନେ ପାଇଥନ୍ ପ୍ରୋଗ୍ରାମିଂ ଶିଖିବାରେ ସକ୍ଷମ ହେବେ ଏବଂ ସେମାନଙ୍କର ମାତୃଭାଷାରେ ସେମାନଙ୍କର କାର୍ଯ୍ୟ କରିପାରିବେ |

## Main method
A Python program doesn't required a main method. The form is just simple:
```
କମ୍ପ୍ୟୁଟର_ନାମ()
[Function]

ତୁମର କମ୍ପ୍ୟୁଟର ନାମ ହେଉଛି: DESKTOP-MRVFB7Q
[Output]

```
The simplest possible Python program that print something


```
ମୁଦ୍ରଣ("ନମସ୍କାର ବିଶ୍ୱବାସି")
```

## Statements

### Printing
The statement `ମୁଦ୍ରଣ` is used to print strings or variables.
Printing a string
```
ମୁଦ୍ରଣ "ଜୟ ସାଇରାମ |"
```
Printing a variable
```
ମୁଦ୍ରଣ myvar
```
### Input
The statement `ନିବେଶ` is used to take input from user.

### Declaring variables
Python supports Unicode. You can give any name to your variable, but it must not started with a number or any special characters. A value must be given to the variable when it is declared.
```
ପ୍ରଥମନାମ = ରାମ

ବୟସ = 15
```
#### Arithmetic operations
Plus
```
ଯୋଗ(),ମିଶାଣ()
```
Minus
```
ବିଯୁକ୍ତ()
```
Multiplication
```
ଗୁଣନ()
```
Division
```
ହରଣ()
```

All the arithmetic operations have the same precedence.

**Example** `ହରଣ(40,2)`

```
a=25
b=25
ମିଶାଣ(a,b)
```

## Sorting



Bubble sort
```
କ୍ରମ()
```
Merge sort
```
ଭାଗମିଶାଅକ୍ରମ()
```
Insertion sort
```
ବଡକ୍ରମ()
```
Selection sort
```
ଚୟନକ୍ରମ()
```

**Example** `ଭାଗମିଶାଅକ୍ରମ`
```
def ଭାଗମିଶାଅକ୍ରମ(unsorted_list):
   if len(unsorted_list) <= 1:
      return unsorted_list
# Find the middle point and devide it
   middle = len(unsorted_list) // 2
   left_list = unsorted_list[:middle]
   right_list = unsorted_list[middle:]

   left_list = ଭାଗମିଶାଅକ୍ରମ(left_list)
   right_list = ଭାଗମିଶାଅକ୍ରମ(right_list)
   return list(merge(left_list, right_list))
```

### Searching
These are different searching techniques that are being used .

Linear search
```
ଖୋଜିବା()
```
Binary search
```
ଶୀଘ୍ରଖୋଜିବା()
```
Jump search
```
ଅତିକ୍ରମକରିଖୋଜିବା()
```
Interpolation Search
```
ପ୍ରକ୍ଷେପ()
```
Fibonacci Search
```
ଫିବୋନାକ୍ସିସନ୍ଧାନ()
```

**Example** `ଖୋଜିବା`
```
def  ଖୋଜିବା(lys, element):
    for i in range (len(lys)):
        if lys[i] == element:
            return i
    return -1
```

## Platform and OS Module

For Help!
```
ସାହାଯ୍ୟ()
```
For File Size
```
ଓଜନ(ଫାଇଲ୍ ନାମ)
```
Files in folder
```
କଣଅଛି(ଫୋଲ୍ଡର ନାମ)
```
For Network Info
```
ମୁଦ୍ରଣ(ନେଟୱର୍କ_ତଥ୍ୟ)
```
For System Name
```
କମ୍ପ୍ୟୁଟର_ନାମ()
```
For IP address
```
କମ୍ପ୍ୟୁଟର_ଠିକଣା()
```
For Processor Name
```
ମୁଦ୍ରଣ(ସଞ୍ଚାଳକ)
```
For Platform Info
```
ମୁଦ୍ରଣ(ପରିଚାଳନାନାମସଂସ୍କରଣ)
```
## Feature examples
କମ୍ପ୍ୟୁଟର_ନାମ()


କମ୍ପ୍ୟୁଟର_ଠିକଣା()

```
ତୁମର କମ୍ପ୍ୟୁଟର ନାମ ହେଉଛି: DESKTOP-MRVFB7Q
ତୁମର କମ୍ପ୍ୟୁଟର ଠିକଣା ହେଉଛି: 172.108.101.51

```


### Print all the Network Information Regarding System that is being used
Input
```
ମୁଦ୍ରଣ ("ନେଟୱର୍କ_ତଥ୍ୟ")
```
Output
```
['']
['Windows IP Configuration']
['']
['   Host Name . . . . . . . . . . . . : DESKTOP-MRVFB7Q']
['   Primary Dns Suffix  . . . . . . . : ']
['   Node Type . . . . . . . . . . . . : Hybrid']
['   IP Routing Enabled. . . . . . . . : No']
['   WINS Proxy Enabled. . . . . . . . : No']
['']
['Ethernet adapter Ethernet:']
['']
['   Media State . . . . . . . . . . . : Media disconnected']
['   Connection-specific DNS Suffix  . : ']
['   Description . . . . . . . . . . . : Realtek PCIe FE Family Controller']
['   Physical Address. . . . . . . . . : 58-8A-5A-14-F8-E4']
['   DHCP Enabled. . . . . . . . . . . : Yes']
['   Autoconfiguration Enabled . . . . : Yes']
['']
['Ethernet adapter Ethernet 3:']
['']
['   Connection-specific DNS Suffix  . : ']
['   Description . . . . . . . . . . . : Remote NDIS based Internet Sharing Device']
['   Physical Address. . . . . . . . . : EE-DB-27-4E-97-FB']
['   DHCP Enabled. . . . . . . . . . . : Yes']
['   Autoconfiguration Enabled . . . . : Yes']
['   IPv6 Address. . . . . . . . . . . : 2409:4062:211c:401c:f0f1:3e90:1f62:d2f8(Preferred) ']
['   Temporary IPv6 Address. . . . . . : 2409:4062:211c:401c:e053:f63a:1cc4:81fd(Preferred) ']
['   Link-local IPv6 Address . . . . . : fe80::f0f1:3e90:1f62:d2f8%43(Preferred) ']
['   IPv4 Address. . . . . . . . . . . : 192.168.103.82(Preferred) ']
['   Subnet Mask . . . . . . . . . . . : 255.255.255.0']
['   Lease Obtained. . . . . . . . . . : Thursday, 20 January 2022 12:26:10 pm']
['   Lease Expires . . . . . . . . . . : Thursday, 20 January 2022 3:26:04 pm']
['   Default Gateway . . . . . . . . . : fe80::6877:55ff:fe7e:3783%43']
['                                       192.168.103.169']
['   DHCP Server . . . . . . . . . . . : 192.168.103.169']
['   DHCPv6 IAID . . . . . . . . . . . : 726564343']
['   DHCPv6 Client DUID. . . . . . . . : 00-01-00-01-28-E3-27-AC-58-8A-5A-14-F8-E4']
['   DNS Servers . . . . . . . . . . . : 192.168.103.169']
['                                       2409:4062:211c:401c::32']
['   NetBIOS over Tcpip. . . . . . . . : Enabled']
['']
['Wireless LAN adapter Local Area Connection* 1:']
['']
['   Media State . . . . . . . . . . . : Media disconnected']
['   Connection-specific DNS Suffix  . : ']
['   Description . . . . . . . . . . . : Microsoft Wi-Fi Direct Virtual Adapter']
['   Physical Address. . . . . . . . . : B2-52-16-32-7D-C7']
['   DHCP Enabled. . . . . . . . . . . : Yes']
['   Autoconfiguration Enabled . . . . : Yes']
['']
['Wireless LAN adapter Local Area Connection* 2:']
['']
['   Media State . . . . . . . . . . . : Media disconnected']
['   Connection-specific DNS Suffix  . : ']
['   Description . . . . . . . . . . . : Microsoft Wi-Fi Direct Virtual Adapter #2']
['   Physical Address. . . . . . . . . : C2-52-16-32-7D-C7']
['   DHCP Enabled. . . . . . . . . . . : Yes']
['   Autoconfiguration Enabled . . . . : Yes']
['']
['Wireless LAN adapter Wi-Fi:']
['']
['   Media State . . . . . . . . . . . : Media disconnected']
['   Connection-specific DNS Suffix  . : ']
['   Description . . . . . . . . . . . : Qualcomm QCA9377 802.11ac Wireless Adapter']
['   Physical Address. . . . . . . . . : B2-52-DD-32-FD-53']
['   DHCP Enabled. . . . . . . . . . . : Yes']
['   Autoconfiguration Enabled . . . . : Yes']
[]

```
### How to use ```ସାହାଯ୍ୟ()```

Input


```ମୁଦ୍ରଣ(ସାହାଯ୍ୟ('modules'))```
Output


```
Please wait a moment while I gather a list of all available modules...

2                   _testcapi           genericpath         quopri
2d_list             _testconsole        getopt              random
3                   _testimportmultiple getpass             random_
And_or              _testinternalcapi   gettext             re
Args_               _testmultiphase     glob                reprlib
Delete_OSmod        _thread             graphlib            requests
Dictionary          _threading_local    gzip                return
Index_operator      _tkinter            hashlib             rlcompleter
Input               _tracemalloc        heapq               runpy
Math                _uuid               helpp               sched
Method_OverRide     _virtualenv         hmac                scope_var
Method_chaining     _warnings           html                sear
Modules@            _weakref            http                secrets
Multi_Level_inheritance _weakrefset         idlelib             select
Multiple_Inheritance _winapi             idna                selectors
Name                _xxsubinterpreters  if_else             set
Nested              _zoneinfo           imaplib             setuptools
OS_module_2         abc                 imghdr              shelve
Quiz                abstract_class      imp                 shlex
Read_file           aifc                import_             shutil
Rock_Paper_Scisser  allalgo             importlib           signal
TypeCast            antigravity         inb                 site
Untitled-1          argparse            inheritans_poop     six
__future__          array               inspect             slice
_abc                ast                 io                  smtpd
_aix_support        asynchat            ipaddress           smtplib
_ast                asyncio             itertools           sndhdr
_asyncio            asyncore            json                socket
_bisect             atexit              keyword             socketserver
_blake2             audioop             keyword_arg         soupsieve
_bootlocale         base64              kwargs              sqlite3
_bootsubprocess     bdb                 lib2to3             sre_compile
_bz2                binascii            linecache           sre_constants
_codecs             binhex              list_               sre_parse
_codecs_cn          bisect              locale              ssl
_codecs_hk          bs4                 logging             star_loop
_codecs_iso2022     builtins            loops               stat
_codecs_jp          bz2                 loos_for            statistics
_codecs_kr          cProfile            lzma                string
_codecs_tw          calendar            mailbox             stringprep
_collections        car                 mailcap             struct
_collections_abc    certifi             main                subprocess
_compat_pickle      cgi                 marshal             sunau
_compression        cgitb               math                super_class
_contextvars        charset_normalizer  mimetypes           symbol
_csv                chunk               mmap                symtable
_ctypes             cmath               modulefinder        sys
_ctypes_test        cmd                 modulesHelp         sysconfig
_datetime           code                msilib              tabnanny
_decimal            codecs              msvcrt              tarfile
_distutils_hack     codeop              multiprocessing     telnetlib
_dlib_pybind11      collections         nested_args         tempfile
_elementtree        colorsys            nested_exmpl        test
_functools          compileall          netrc               textwrap
_hashlib            concurrent          nntplib             this
_heapq              configparser        nt                  threading
_imp                contextlib          ntpath              time
_io                 contextvars         nturl2path          timeit
_json               control_loop        numbers             tkinter
_locale             copy                numpy               token
_lsprof             copying_file        obj_car             tokenize
_lzma               copyreg             odia                trace
_markupbase         crypt               opcode              traceback
_md5                csv                 open_file           tracemalloc
_msi                ctypes              operator            tty
_multibytecodec     curses              optparse            tuple_
_multiprocessing    cv2                 os                  turtle
_opcode             dataclasses         os_details          turtledemo
_operator           datetime            os_module           types
_osx_support        dateutil            pandas              typing
_overlapped         dbm                 parser              unicodedata
_peg_parser         decimal             pathlib             unittest
_pickle             difflib             pdb                 urllib
_py_abc             dis                 pickle              urllib3
_pydecimal          distutils           pickletools         uu
_pyio               dlib                pip                 uuid
_queue              doctest             pipes               venv
_random             email               pkg_resources       warnings
_sha1               encodings           pkgutil             wave
_sha256             ensurepip           platform            weakref
_sha3               enum                plistlib            webbrowser
_sha512             errno               poplib              wheel
_signal             exception_          posixpath           winreg
_sitebuiltins       faulthandler        pprint              winsound
_socket             file_edit           profile             wsgiref
_sqlite3            filecmp             pstats              xdrlib
_sre                fileinput           pty                 xml
_ssl                fnmatch             py_compile          xmlrpc
_stat               format              pyclbr              xxsubtype
_statistics         formatter           pydoc               zipapp
_string             fractions           pydoc_data          zipfile
_strptime           ftplib              pyexpat             zipimport
_struct             function_           pyfiglet            zlib
_symtable           functools           pytz                zoneinfo
_testbuffer         gc                  queue               

Enter any module name to get more help.  Or, type "modules spam" to search
for modules whose name or summary contain the string "spam".

None

Process finished with exit code 0
```

### FizzBuzz Implementation
https://gist.github.com/georg/9224355
