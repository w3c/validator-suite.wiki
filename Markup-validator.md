## install/configuration

### as root

```bash
apt-get install libsgml-parser-opensp-perl libconfig-general-perl libencode-perl libencode-hanextra-perl libhtml-encoding-perl libhtml-template-perl libjson-perl libxml-perl libxml-libxml-perl libnet-ip-perl
```

### as validator

Clone latest version (includes DTD)

```bash
hg clone https://dvcs.w3.org/hg/markup-validator
```

Set the `Base` in the configuration file

```bash
cd markup-validator
sed -i "s|^.*#Base.*$|  Base = $(pwd)|" htdocs/config/validator.conf
```

Configure environment:

```bash
export W3C_VALIDATOR_CFG="$(pwd)/htdocs/config/validator.conf"
```

Test that everything is ok:

```bash
./httpd/cgi-bin/check uri=http://www.w3.org/ output=ucn
```

## docs

### related to installation

* https://lists.w3.org/Archives/Team/w3t-archive/2012May/0329.html
* http://validator.w3.org/source/
* http://validator.w3.org/docs/install.html

### faking CGI environment

* http://www.emerson.emory.edu/services/wndocs/appendixD.html
* http://www.rexswain.com/cgi-bin/environment.cgi
* https://alisterwest.com/code/post-image-to-cgi-script
* http://stackoverflow.com/questions/2224158/how-can-i-send-post-and-get-data-to-a-perl-cgi-script-via-the-command-line

## debugging

This will save the form in `test.out`

``` perl
my $q = CGI->new();
open (OUT,'>>','test.out') || die;
$q->save(\*OUT);
```

This will dump the stacktrace

``` perl
use Devel::StackTrace;
print STDERR Devel::StackTrace->new->as_string; 
```

This will dump the content of a complex structure

``` perl
use Data::Dumper qw(Dumper);
print STDERR Dumper(\%{$File->{Opt}});
```
