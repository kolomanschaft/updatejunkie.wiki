### Requirements

Install all requirements by using your favourite package manager, like `pip`

    pip install -r requirements.txt

### Running UpdateJunkie

To launch UJ simply run `junkie.py`:

    python3 junkie.py

At launch UJ will look for a command script at `config/updatejunkie.json`. However, you can use arbitrary command scripts and pass them as an argument:

    python3 junkie.py -f path/to/commandscript.json

See `config/willhaben.json.example` to get started. Use the launch script to properly bootstrap UJ. Although you can use any number of all available [commands] in the launch script, it is practical to use a proper client to do more complex things like setting up observers.

### Web Client

UJ has a polymer web client called ControlJunkie. After starting UJ the web client can be reached under `http://localhost:8118/`. The client is currently under development and not fully functional yet.

You can also start UJ without a command script and configure it using only the JSON API.

For a full list of commands and how to use the API see the [commands] page.

[commands]: https://github.com/kolomanschaft/updatejunkie/wiki/Commands