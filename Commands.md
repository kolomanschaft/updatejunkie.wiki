Commands can be delivered in two ways:

* JSON command scripts
* The web API (JSON)

Upcoming is a list of all available commands. All of them are available via command scripts and the web API except for `web_settings`. This command restarts the web service in the process and is therefore not available via the web API.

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

#### create_observer

Adds a new observer and activates it. This is the most complex command as it contains the whole configuration for an observer. Therefore here is a brief explanation about what each element does. It might be worth mentioning that none of the root-level elements is optional.

__name__: The observer's name<br />
__profile__: The website's profile. More about profiles in the next section<br />
__url__: The URL of the page where the articles are located<br />
__store__: If `true`, UpdateJunkie remembers already processed ads upon restarts<br />
__interval__: Time between two polls<br />
__criteria__: A list of trigger criteria

You can specify a set of criteria which have to be satisfied in order to trigger notifications (logical AND). If at least one criterion doesn't match, no notification will be triggered. (Note: There might be efforts in the future to enable building complex logical expressions with triggers as atomic elements.)

__tag__: The name of the tag as defined in the website profile<br />
__type__: One out of `keywords_any`, `keywords_all`, `keywords_not`, `less_than`, `greater_than`<br />
__keywords__: A list of keywords (only available for types `keywords_*`)<br />
__limit__: A number value that is the upper or lower bound of an integer or float type tag (only available for criterion types `less_than` and `greater_than`)

Example:
```JSON
{
    "command": "create_observer",
    "name": "Reboarder",
    "profile": "Willhaben",
    "url": "http://www.willhaben.at/iad/kaufen-und-verkaufen/marktplatz?CATEGORY/MAINCATEGORY=68&CATEGORY/SUBCATEGORY=3914&BABYPRAMS_DETAIL=1",
    "store": true,
    "interval": 120,
    "criteria":
    [
        {
            "tag": "description",
            "type": "keywords_any",
            "keywords": [ "reboarder", "re-board", "re-boarder" ]
        },
        {
            "tag": "price",
            "type": "less_than",
            "limit": 350
        }
    ]
}
```

Response: *None*

#### add_notification

Adds a notification to an existing observer. Whenever an ad matches the observer's criteria all attached notifications will be triggered.

__type__: The notification type. At this moment `email` is the only option.<br />
__observer__: The name of the observer to which the notification should be attached.<br />

The following keys are depending on the notification type.

##### Type `email`

__from__: What appears in the email's sender-header.<br />
__to__: The email recipients (this value is an array!).<br />
__mime_type__: The email MIME-type.<br />
__subject__: The email subject.<br />
__body__: The email body.<br />

Note: The email notification needs a properly configured SMTP server (command `smtp_config`). Otherwise the command will fail. 

Example:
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

Response: *None*

#### get_observer

Returns a data structure that contains the same elements as the `create_observer` command except for the `command` specifier itself. You could take the response directly to add the same observer.

Example:
```JSON
{
	"command": "get_observer",
	"name": "Reboarder"
}
```

Response:
```JSON
{
    "command": "create_observer",
    "name": "Reboarder",
    "profile": "Willhaben",
    "url": "http://www.willhaben.at/iad/kaufen-und-verkaufen/marktplatz?CATEGORY/MAINCATEGORY=68&CATEGORY/SUBCATEGORY=3914&BABYPRAMS_DETAIL=1",
    "store": true,
    "interval": 120,
    "criteria":
    [
        {
            "tag": "description",
            "type": "keywords_any",
            "keywords": [ "reboarder", "re-board", "re-boarder" ]
        },
        {
            "tag": "price",
            "type": "less_than",
            "limit": 350
        }
    ]
}
```

#### smtp_config

Set the SMTP configuration used to send emails.

Example:
```JSON
{
	"command": "smtp_config",
	"host": "smtp.example.com",
	"port": 587,
	"user": "felix_the_cat",
	"pass": "fracking_password"
}
```

Response: *None*

## Profiles

Profiles are stored in the `profiles` Python package. A profile specifies how to parse a certain content-based website. The heart of a profile is the method `parse(html)`. It takes a string containing HTML code and returns an iterator yielding the parsed ads.

If you want to extend UpdateJunkie to parse new websites you just have to create a new profile. Your are welcome to send me a pull request for profiles you've created.

### Profile Creation

All profiles are derived from a base class `ProfileBase`. This is your starting point. Create a new module within the `profile` package that has the same name as your profile. Create a new class derived from `ProfileBase` and implement all required properties and methods.

#### Required Properties

__tags__: A dictionary containing all tags as its keys that define a single ad. The values should be default values that define the tag's type. A parsed ad should be represented by an identical dictionary (with different values).<br />
__key_tag__: The name of a tag that can be used as identifier. The key tag must be unique and time-invariant.<br />
__datetime_tag__: The name of a tag that contains a datetime. If the website does not provide time information for ads you could use the time the ad was parsed.<br />

#### Required methods

__parse(html)__: Takes a string containing HTML code of the website and returns an iterator. Every iteration should yield a parsed ad encoded as a dictionary. The dictionary should have the same keys as the `tags` property.<br />

#### Optional Properties

__paging_param__: The name of a HTTP parameter that can be used to indicate the page (e.g. http://example.com/?p=2).<br />
__paging_param_init__: The value of the paging parameter that belongs to the first page.<br />
__paging_method__: The HTTP method of the paging parameter (GET, POST).<br />
__encoding__: The content encoding of the website (in case the charset is not specified in the HTML head).<br />

## Known issues

* Profile `Willhaben`: If an ad article is free or the article is already sold the price is not recognized correctly and causes the observer to ignore a set price limit.
