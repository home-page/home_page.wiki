# Setting initializers
Check if the settings table exist before you store settings in the database with Setting.table_exists?.

# Default values

If you change a default through Setting.defaults['namespace.key'] then you should also execute Rails.cache.delete('settings:namespace.key') to see the change and put that code in a "post gem installer hook".