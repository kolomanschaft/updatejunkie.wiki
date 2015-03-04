### Requirements

Install all requirements by using your favourite package manager, like `pip`

    pip install -r requirements.txt

### Running UpdateJunkie

To launch UpdateJunkie simply run `main.py`:

    python3 main.py

UpdateJunkie will look for a command script at `config/updatejunkie.json`. However, you can create arbitrary command scripts and pass them as an argument:

    python3 main.py path/to/commandscript.json

### The Web Client

This way you can create various command scripts and run multiple instances simultaneously, if desired. Use `files/willhaben.json.example` as a template.

UpdateJunkie has a polymer web client called ControlJunkie. After starting UpdateJunkie the web client can be reached under `http://localhost:8118/`. The client is currently under development and not fully functional yet.

You can also start UpdateJunkie without a command script and configure it using only the JSON API.

For a full list of commands and how to use them see the [commands] page.

[commands]: https://github.com/kolomanschaft/updatejunkie/wiki/Commands