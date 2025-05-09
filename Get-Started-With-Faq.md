# Get Started with a simple FAQ
## What is VSS?

VSS is an acronym to Var Stream Server. It is a server of variables, a central place where system can store, get and share states. It allow you to set and get variables using simple requests (that can be done via HTTP or a custom protocol, named 'VSTP').
Furthermore, VSS allow you to 'Listen' to variables changes, avoiding the need to pull the server to get updates. It allow variables to work like streams of data (given the name of the server: VSS).

VSS also can be used as a simple key-value storage. VSS store data in an nested way, like a giant JSON structure. You can even get all data structure of an app in a single request.

## May I have some example?
Of course. Lets see how to do some things with VSS (using its HTTP API).

Run the VSS:
```bash
cd /path/to/vss
./vss &
```

Set data
```bash
curl -X POST -d "my value" http://localhost:5024/path/to/my/variable
```

Get the data
```bash
curl http://localhost:5024/path/to/my/variable
#output: {"_value":"my value"}
```
Note: In JSON results, all values will came in properties named '_value' because variables can hold its own value and children variables at same time.

## How to listen/subscribe a variable?
You can subscribe a variable via websocket
```bash
wscat -c ws://192.168.100.2:5024/path/to/my/variable
```
