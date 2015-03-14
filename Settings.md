You'll find the settings for the core and all installed modules when you are signed in under Settings in the menu.

# Default values

Every setting has a default value.
If you set a setting to blank, the previous custom setting will be deleted and the default setting will be used again. For a different behaviour in the future see [#52](https://github.com/home-page/home_page/issues/52).

Developers: if you change a default through Setting.defaults['namespace.key'] then you should also execute Rails.cache.delete('settings:namespace.key') to see the change.