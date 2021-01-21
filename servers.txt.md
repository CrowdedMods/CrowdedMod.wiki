# This page is outdated.
<br/><br/><br/><br/>Servers.txt file includes information about custom servers (you can't use Crowded Mod features in official servers). <br/>
This file should be located in Among Us game directory and either obtained by asking server owner or by setting it up yourself.

### servers.txt template
Lines marked with # are ignored by servers parser.
```# Name ip[[:]port]
Local 127.0.0.1 22023
"Local again" 127.0.0.1:22023
localhost 127.0.0.1
```
Servers.txt supports:
- Among Us [text formatting engine](https://wiki.weewoo.net/wiki/Text).
- Ip without the port (22023 is default)