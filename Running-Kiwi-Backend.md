The Kiwi client application needs running API and document session servers to work.

#### Run the Kiwi API server

To run the Node.js server, follow the instructions in the readme.md file of the [kiwi-node-server](https://github.com/Musicoll/kiwi-node-server) repository

#### Run the document session server

First create a `.json` config file somewhere (ie a `dev.json` file in a `/config` directory next to the server binary).

The `.json` file must contain:
- A `port` entry to specify the session port to use to serve documents.
- A `backend_directory` entry to specify directory in which documents are saved.

ex:
```json
{
  "port": 9090,
  "backend_directory": "./server_backend"
}
```

You can then launch the server by typing:

```shell
$ ./Server -f ./config/dev.json
```