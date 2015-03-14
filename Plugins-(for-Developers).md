# Settings

You should make sure that the value of each setting is compatible with JSON. Think of JSON.parse([:example1, :example2].to_json) becomes ['example1', 'example2'].  
We need this e.g. for the setting update method which will parse the form input value as JSON if the form input value is a string and the default value is an array or hash.