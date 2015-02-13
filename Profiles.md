Profiles are stored in the `profiles` Python package. A profile specifies how to parse a certain content-based website. The heart of a profile is the method `parse(html)`. It takes a string containing HTML code and returns an iterator yielding the parsed ads.

If you want to extend UpdateJunkie to parse new websites you just have to create a new profile. Your are welcome to send me a pull request for profiles you've created.

### Profile Creation

All profiles are derived from a base class `ProfileBase`. This is your starting point. Create a new module within the `profile` package that has the same name as your profile. Create a new class derived from `ProfileBase` and implement all required properties and methods.

#### Required Properties

__tags__: A dictionary containing all tags as keys that define a single ad of that website. The values should be default values that define the tag's type. A parsed ad should be represented by a dictionary with the same keys holding the parsed values.<br />
__key_tag__: The name of a tag that can be used as identifier. The key tag must be unique and time-invariant.<br />
__datetime_tag__: The name of a tag that contains a datetime object. If the website does not provide time information for ads you could use the time the ad was parsed.<br />

#### Required methods

__parse(html)__: Takes a string containing HTML code of the website and returns an iterator. Every iteration should yield a parsed ad encoded as a dictionary. The dictionary should have the same keys as the `tags` property.<br />

#### Optional Properties

__paging_param__: The name of a HTTP parameter that can be used to indicate the page (e.g. http://example.com/?p=2).<br />
__paging_param_init__: The value of the paging parameter that belongs to the first page.<br />
__paging_method__: The HTTP method of the paging parameter (GET, POST).<br />
__encoding__: The content encoding of the website (in case the charset is not specified in the HTML head).<br />