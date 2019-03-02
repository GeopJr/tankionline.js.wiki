# Initialize
### Require it
`const tankionline = require("tankionline.js");`
### Create a new instance
`const Ratings = new tankionline('username', 'lang');`
> If username does not exist, an error will be thrown

> lang is not required, defaults to 'en'

> lang must be a string and must be one of these `en/ru/pl/de/br/es`

> If not, an error will be thrown