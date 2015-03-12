The whole configuration of UpdateJunkie is based on commands. Commands can be send to UpdateJunkie in two ways:

* Via a web API (JSON)
* Via a JSON command script

In general you can launch UpdateJunkie without a command script. After launch UpdateJunkie can be configured using the web-based JSON API. If nothing else was configured (by a command script using the `set_config` command), UpdateJunkie's web server listens on `http://localhost:8118/`. However, it is recommended to use a command script to properly bootstrap UpdateJunkie. The root element in command scripts can either be a dictionary containing a single command, or a list of commands (see `config/updatejunkie.json.example`).

The web API uses the same command infrastructure as command scripts. Therefore all commands are available both ways.

# `list_commands` command

Returns a list of all available commands.

### Command script
```JSON
{
	"command": "list_commands"
}
```

### Web API
__URL__: `<base_url>/api/list/commands`<br/>
__method__: `GET`

#### Response
HTTP state: 200 (OK)<br />
JSON payload:
```JSON
["<command1>", "<command2>", ...]
```

# `list_observers` command

Returns a list of all observers which are currently registered including name and state (PAUSED, RUNNING) of each observer.

### Command script
```JSON
{
	"command": "list_observers"
}
```

### Web API
__URL__: `<base_url>/api/list/observers`<br />
__method__: `GET`

#### Response
HTTP state: 200 (OK)<br />
JSON payload:
```JSON
{
	"observers":
	[
		{ "name" : "MyObserver", "state": "RUNNING" },
		{ "name" : "YourObserver", "state": "RUNNING" },
		{ "name" : "TheirObserver", "state": "PAUSED" }
	]
}
```

# `remove_observer` command

Removes a registered observer.

### Command script
```JSON
{
	"command": "remove_observer",
	"name": "<observer_name>"
}
```

### Web API
__URL__: `<base_url>/api/observer/<name>`<br />
__method__: `DELETE`

#### Response
HTTP state: 200 (OK)<br />
No payload

# `create_observer` command

Registers a new observer and activates it. This is the most complex command as it contains the whole configuration for an observer and it requires a JSON payload in the HTTP request specifying this configuration. Here is a brief explanation about each element in the payload. None of the root-level elements are optional.

__name__: The observer's name<br />
__profile__: The website's profile. More about profiles in the next section<br />
__url__: The URL of the page where the articles are located<br />
__store__: If `true`, UpdateJunkie remembers already processed ads upon restarts<br />
__interval__: Time between two polls<br />
__criteria__: A list of trigger criteria

You can specify a set of criteria which have to be satisfied in order to trigger notifications (logical AND). If at least one criterion doesn't match, no notification will be triggered. (Note: There might be efforts in the future to implement a complete boolean algebra.)

__tag__: The name of the tag as defined in the website profile<br />
__type__: One out of `keywords_any`, `keywords_all`, `keywords_not`, `less_than`, `greater_than`<br />
__keywords__: A list of keywords (only available for types `keywords_*`)<br />
__limit__: A number value that is the upper or lower bound of an integer or float type tag (only available for criterion types `less_than` and `greater_than`)

### Command script
```JSON
{
    "command": "create_observer",
    "name": "MyObserver",
    "profile": "MyProfile",
    "url": "http://www.example.com",
    "store": true,
    "interval": 120,
    "criteria":
    [
        {
            "tag": "description",
            "type": "keywords_any",
            "keywords": [ "word", "perfect", "sucks" ]
        },
        {
            "tag": "price",
            "type": "less_than",
            "limit": 350
        }
    ]
}
```

### Web API
__URL__: `<base_url>/api/observer/<name>`<br />
__method__: `PUT`<br />
JSON payload:
```JSON
{
    "profile": "MyProfile",
    "url": "http://www.example.com",
    "store": true,
    "interval": 120,
    "criteria":
    [
        {
            "tag": "description",
            "type": "keywords_any",
            "keywords": [ "word", "perfect", "sucks" ]
        },
        {
            "tag": "price",
            "type": "less_than",
            "limit": 350
        }
    ]
}
```

#### Response
HTTP state: 200 (OK)<br />
No payload

# `add_notification` command

Adds a notification to an existing observer. Whenever an ad matches the observer's criteria all attached notifications will be triggered. Here is a brief description of the keys in the JSON payload:

__type__: The notification type. At this moment `email` is the only option.<br />
__observer__: The name of the observer to which the notification should be attached.<br />

In case the __type__ is `email` these additional keys are required:

__from__: What appears in the email's sender-header.<br />
__to__: The email recipients (this value is an array!).<br />
__mime_type__: The email MIME-type.<br />
__subject__: The email subject.<br />
__body__: The email body.<br />

Note: The email notification needs a properly configured SMTP server (command `set_config`). Otherwise the command will fail. 

### Command script
```JSON
{
    "command": "add_notification",
    "type": "email",
    "observer": "Reboarder",
    "from": "UpdateJunkie <junkie@example.com>",
    "to": [ "John Doe <john@example.com>" ],
    "mime_type": "text/html",
    "subject": "{title} for {price}",
    "body": "I found a new ad ({datetime}):<br/><br/>\n<b>{title}</b><br/>\nfor € <b>{price}</b><br/><br/>\n<a href=\"{url}\">{url}</a><br/><br/>\nbye!"
}
```

### Web API
__URL__: `<base_url>/api/observer/<name>/notification`<br />
__method__: `POST`<br />
JSON payload:
```JSON
{
    "type": "email",
    "observer": "Reboarder",
    "from": "UpdateJunkie <junkie@example.com>",
    "to": [ "John Doe <john@example.com>" ],
    "mime_type": "text/html",
    "subject": "{title} for {price}",
    "body": "I found a new ad ({datetime}):<br/><br/>\n<b>{title}</b><br/>\nfor € <b>{price}</b><br/><br/>\n<a href=\"{url}\">{url}</a><br/><br/>\nbye!"
}
```

#### Response
HTTP state: 200 (OK)<br />
No payload

# `get_observer` command

Returns a JSON dictionary that contains the same information as the `create_observer` command the observer was created with. You can take the response directly to create the same observer again.

### Command script
```JSON
{
	"command": "get_observer",
	"name": "MyObserver"
}
```

### Web API
__URL__: `<base_url>/api/observer/<name>`<br />
__method__: `GET`<br />

#### Response
HTTP state: 200 (OK)<br />
JSON payload:
```JSON
{
    "name": "MyObserver",
    "profile": "MyProfile",
    "url": "http://www.example.com",
    "store": true,
    "interval": 120,
    "criteria":
    [
        {
            "tag": "description",
            "type": "keywords_any",
            "keywords": [ "word", "perfect", "sucks" ]
        },
        {
            "tag": "price",
            "type": "less_than",
            "limit": 350
        }
    ]
}
```
__NOTE__: Compared to the `create_observer` API command the response contains the additional __name__ key. This key is ignored if you use the same dictionary to create an observer via the web API.

# `set_config` command

Change settings in the server configuration.

<a name="config">The configuration is a hierarchical structure of dictionaries.</a>
```JSON
{
    "smtp":
    {
        "host": "smtp.example.com",
        "port": 587,
        "auth": true,
        "user": "koloman",
        "pwd": "secret123"
    },
    "web":
    {
        "host": "localhost",
        "port": 8118,
    }
}
```

The configuration can be updated by providing a subset of this configuration containing the new values. Therefore a single command can be used to update a single value or the entire configuration. In the following example we want to update username and password for the SMTP server.

### Command script
```JSON
{
    "command": "set_config",
    "config":
    {
        "smtp":
        {
            "user": "NewUser",
            "pwd": "NewPwd123"
        }
    }
}
```

### Web API
__URL__: `<base_url>/api/config/<config_path>`<br />
__method__: `PUT`<br />
__payload__: A JSON construct containing the part of the configuration you want to update.

Particular elements within the configuration can be selected using the `<config_path>` in the URL, or by selecting it using a reconstruction of the configuration with dictionaries, like you would do it in a command script.

The following two examples for setting the SMTP host are equivalent:

#### Example 1
__URL__: `<base_url>/api/config/smtp/host`<br />
__payload__:
```JSON
"smtp.example.com"
```

#### Example 2
__URL__: `<base_url>/api/config`<br />
__payload__:
```JSON
{
    "smtp":
    {
        "host": "smtp.example.com"
    }
}
```

#### Response
HTTP state: 200 (OK)<br />
No payload

# `get_config` command

Returns a subset of the server configuration. The request must contain a config path. The return value is the sub-tree at that location. The last path-element is always included as single root key in the outer-most dictionary. That means that this command _always_ returns a dictionary. This is important because some JSON parsers do not recognize sole numbers or strings as valid JSON. The only special case is an empty path which yields the whole configuration including all root keys.

Find a listing of the whole server configuration [here](#config).

### Command script

In the command script case the path is a dot-separated string in the request dictionary.

```JSON
{
	"command": "get_config",
	"path": "some.config.path"
}
```

### Web API
__URL__: `<base_url>/api/config/<config_path>`<br />
__method__: `GET`<br />

Similar to the `set_config` command the config path is specified in the URL.

#### Response
HTTP state: 200 (OK)<br />
JSON payload: A dictionary containing the part of the configuration you requested.

# `observer_state` command

Returns the current state of an observer (RUNNING, PAUSED).

### Command script
```JSON
{
	"command": "observer_state",
	"name": "MyObserver"
}
```

### Web API
__URL__: `<base_url>/api/observer/<name>/state`<br />
__method__: `GET`<br />

#### Response
HTTP state: 200 (OK)<br />
JSON payload:
```JSON
{
	"state": "RUNNING"
}
```